# Stripe Integration Guide

> Last updated: May 24, 2026

## Critical Rules

**These are non-negotiable for Stripe integration:**

1. ✅ **Dynamic payment methods** — Let Stripe decide which methods to show based on customer location
2. ❌ **Never hardcode `payment_method_types`** — Stripe doesn't support this for most use cases
3. ❌ **Never use deprecated APIs** — Charges API, Sources API, Card Element are obsolete
4. ✅ **Use modern APIs** — Checkout Sessions, PaymentIntents, Payment Element, SetupIntents

## API Keys

### Development Keys
```env
# .env.local (NOT committed to Git)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxxxx
STRIPE_SECRET_KEY=sk_test_xxxxx
```

### Key Types
- **Publishable Key** (`pk_test_...`): Safe to expose in client code (Stripe.js, Payment Element)
- **Secret Key** (`sk_test_...`): Server-only, keep private in environment variables
- **Restricted API Keys (RAKs)** (`rk_test_...`): Preferred over master secret keys — grant only needed permissions

### Environment Variables
```env
# Public (safe for browser)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...

# Server-only (secret)
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

## Payment Flows

### 1. Checkout Sessions (Recommended for Simple Checkout)

**Use case:** One-time purchases, redirect to Stripe-hosted checkout

```typescript
// app/api/checkout/route.ts
import Stripe from 'stripe'
import { NextResponse } from 'next/server'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

export async function POST(request: Request) {
  const { items, returnUrl } = await request.json()
  
  const session = await stripe.checkout.sessions.create({
    payment_method_types: ['card'],  // ❌ Don't hardcode this
    // ✅ Instead, let Stripe decide dynamically
    
    line_items: items.map((item: any) => ({
      price_data: {
        currency: 'usd',
        product_data: {
          name: item.name,
          images: [item.image],
        },
        unit_amount: item.price * 100,  // Stripe uses cents
      },
      quantity: item.quantity,
    })),
    
    mode: 'payment',
    success_url: `${returnUrl}/success?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${returnUrl}/cancel`,
    
    // Recommended: Store metadata for later reference
    metadata: {
      order_id: items[0].orderId,
      customer_id: items[0].customerId,
    },
  })
  
  return NextResponse.json({ sessionId: session.id })
}
```

### 2. Payment Element (Recommended for Custom Checkout)

**Use case:** Custom checkout form with dynamic payment methods

```typescript
// app/api/payment-intent/route.ts
import Stripe from 'stripe'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

export async function POST(request: Request) {
  const { amount, currency = 'usd', customerId } = await request.json()
  
  const paymentIntent = await stripe.paymentIntents.create({
    amount: amount * 100,  // Convert to cents
    currency,
    customer: customerId,  // Optional: associate with customer
    
    // ✅ DON'T hardcode payment_method_types
    // ✅ Let Stripe rank payment methods dynamically
    
    metadata: {
      order_id: request.headers.get('x-order-id'),
    },
  })
  
  return Response.json({
    clientSecret: paymentIntent.client_secret,
  })
}
```

**Client-side:**
```typescript
'use client'

import { loadStripe } from '@stripe/js'
import { Elements, PaymentElement, useElements, useStripe } from '@stripe/react-stripe-js'
import { useEffect, useState } from 'react'

export default function CheckoutForm() {
  const stripe = useStripe()
  const elements = useElements()
  const [clientSecret, setClientSecret] = useState('')
  
  useEffect(() => {
    // Create PaymentIntent on server
    fetch('/api/payment-intent', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ amount: 99.99, currency: 'usd' }),
    })
      .then(r => r.json())
      .then(data => setClientSecret(data.clientSecret))
  }, [])
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    
    if (!stripe || !elements) return
    
    const { error: submitError } = await elements.submit()
    if (submitError) {
      console.error(submitError.message)
      return
    }
    
    const { error } = await stripe.confirmPayment({
      elements,
      clientSecret,
      confirmParams: {
        return_url: `${window.location.origin}/success`,
      },
    })
    
    if (error) {
      console.error(error.message)
    }
  }
  
  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement />
      <button type="submit" disabled={!stripe}>Pay</button>
    </form>
  )
}
```

### 3. SetupIntent (For Subscriptions & Saved Cards)

**Use case:** Save payment method for future charges

```typescript
// app/api/setup-intent/route.ts
import Stripe from 'stripe'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

export async function POST(request: Request) {
  const { customerId } = await request.json()
  
  const setupIntent = await stripe.setupIntents.create({
    customer: customerId,
    payment_method_types: ['card'],
  })
  
  return Response.json({
    clientSecret: setupIntent.client_secret,
  })
}
```

## Webhooks

### Create Webhook Endpoint

```typescript
// app/api/webhooks/stripe/route.ts
import Stripe from 'stripe'
import { NextResponse } from 'next/server'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

export async function POST(request: Request) {
  const body = await request.text()
  const signature = request.headers.get('stripe-signature')!
  
  let event: Stripe.Event
  
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    )
  } catch (error: any) {
    return NextResponse.json(
      { error: `Webhook error: ${error.message}` },
      { status: 400 }
    )
  }
  
  switch (event.type) {
    case 'payment_intent.succeeded':
      await handlePaymentSuccess(event.data.object as Stripe.PaymentIntent)
      break
      
    case 'checkout.session.completed':
      await handleCheckoutSuccess(event.data.object as Stripe.Checkout.Session)
      break
      
    case 'charge.failed':
      await handleChargeFailed(event.data.object as Stripe.Charge)
      break
  }
  
  return NextResponse.json({ received: true })
}

async function handlePaymentSuccess(paymentIntent: Stripe.PaymentIntent) {
  const orderId = paymentIntent.metadata?.order_id
  const customerId = paymentIntent.metadata?.customer_id
  
  // Update order status in database
  console.log(`Order ${orderId} paid!`)
  // await updateOrder(orderId, { status: 'paid' })
}

async function handleCheckoutSuccess(session: Stripe.Checkout.Session) {
  const orderId = session.metadata?.order_id
  
  // Mark order as paid
  console.log(`Checkout session completed for order ${orderId}`)
  // await updateOrder(orderId, { status: 'paid' })
}

async function handleChargeFailed(charge: Stripe.Charge) {
  console.error(`Charge failed for order ${charge.metadata?.order_id}`)
  // await updateOrder(charge.metadata?.order_id, { status: 'failed' })
}
```

### Register Webhook in Stripe Dashboard

1. Go to Stripe Dashboard → Developers → Webhooks
2. Add endpoint: `https://yourdomain.com/api/webhooks/stripe`
3. Events to listen for:
   - `payment_intent.succeeded`
   - `checkout.session.completed`
   - `charge.failed`
4. Copy webhook secret (`whsec_...`) to `.env.local`

## Customer Management

### Create Customer
```typescript
const customer = await stripe.customers.create({
  email: 'user@example.com',
  name: 'John Doe',
  metadata: {
    user_id: 'db-user-123',
  },
})

// Save customer.id to your database
```

### Retrieve Customer
```typescript
const customer = await stripe.customers.retrieve(customerId)
console.log(customer.email, customer.name)
```

### Update Customer
```typescript
await stripe.customers.update(customerId, {
  email: 'newemail@example.com',
  metadata: {
    vip: 'true',
  },
})
```

### List Customer's Payment Methods
```typescript
const paymentMethods = await stripe.paymentMethods.list({
  customer: customerId,
  type: 'card',
})

paymentMethods.data.forEach(pm => {
  console.log(`Card: ${pm.card?.last4}`)
})
```

## Subscriptions

### Create Subscription
```typescript
const subscription = await stripe.subscriptions.create({
  customer: customerId,
  items: [
    {
      price: 'price_1234567890abcdef',  // Price ID from Stripe Dashboard
    },
  ],
  payment_behavior: 'default_incomplete',
  expand: ['latest_invoice.payment_intent'],
})

// Return client secret for payment (if required)
```

### Cancel Subscription
```typescript
await stripe.subscriptions.update(subscriptionId, {
  cancel_at_period_end: true,  // Cancel at end of billing cycle
})

// Or immediately cancel
await stripe.subscriptions.del(subscriptionId)
```

## Error Handling

```typescript
try {
  const session = await stripe.checkout.sessions.create({
    // ...
  })
} catch (error: any) {
  if (error.type === 'StripeInvalidRequestError') {
    console.error('Invalid request:', error.message)
  } else if (error.type === 'StripeAuthenticationError') {
    console.error('Authentication failed:', error.message)
  } else {
    console.error('Stripe error:', error.message)
  }
  
  return Response.json(
    { error: error.message },
    { status: 400 }
  )
}
```

## Testing

### Use Test Cards
```
Success: 4242 4242 4242 4242
Failure: 4000 0000 0000 0002
Requires Auth: 4000 2500 0000 3155
```

### Expiry & CVC
- Expiry: Any future date (e.g., 12/25)
- CVC: Any 3 digits (e.g., 123)

## Security Checklist

- [ ] Never expose secret key in client code
- [ ] Never log payment details (email is OK)
- [ ] Use Restricted API Keys (RAKs) for production
- [ ] Validate webhook signatures
- [ ] Use HTTPS in production
- [ ] Store Stripe customer IDs, not payment methods
- [ ] Never store card details — let Stripe handle it

## Best Practices

### ✅ Do
- Use Checkout Sessions or Payment Element for simple flows
- Store `stripe_customer_id` in your database
- Validate amounts server-side before creating charges
- Log transaction IDs and metadata for support
- Use idempotency keys for retry safety

### ❌ Don't
- Use legacy Charges API
- Hardcode `payment_method_types`
- Store card data directly
- Trust client-side amounts — validate on server
- Ignore webhook events (use them to update order status)

## Quick Reference

| Task | API | Use Case |
|---|---|---|
| One-time payment | Checkout Sessions | Hosted checkout |
| Custom checkout | Payment Element + PaymentIntent | Custom UI |
| Save card | SetupIntent | Recurring billing |
| Subscription | Subscriptions API | Monthly charges |
| Refund | Refunds API | Money back |
| Webhooks | Events | Async updates |

## Resources

- **Stripe Docs:** https://stripe.com/docs
- **API Reference:** https://stripe.com/docs/api
- **Payments Guide:** https://stripe.com/docs/payments
- **Subscriptions:** https://stripe.com/docs/billing/subscriptions
- **Webhooks:** https://stripe.com/docs/webhooks

---

**Done!** You now have a complete Stripe integration guide for your Next.js 16 project.