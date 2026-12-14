# Holiday Seasons (`holidayseasons.in`) — System Architecture

## 1. Project Overview

**Holiday Seasons** (`holidayseasons.in`, WhatsApp: `+91 7373736405`) is a responsive travel booking web application designed for holiday package discovery, enquiry capture, itinerary management, and concierge-assisted bookings.

### Core Capabilities

- **Public Storefront & Best-Rate Assurance**: Responsive destination and package catalog highlighting verified pricing, best-rate assurance comparisons, instant package discovery (including lowest-price lookups), and direct WhatsApp/support/contact flows.
- **AI Chatbot & AI Voice Agent**: Omnichannel conversational assistants powered by Claude that answer destination/package questions, surface cheapest matching packages, capture lead details, and automatically create or update enquiry tickets without duplicate rows.
- **Automated Ticket Sync to Google Sheets**: Every enquiry created or updated via Web Form, AI Chatbot, AI Voice Agent, WhatsApp, or Admin Dashboard is persisted in the primary database and synced in-place (by `Ticket_ID`) to a shared Google Sheet with structured `Follow_Up_Tag` values for sales ops tracking.
- **Customer Portal**: Authenticated self-service area where travelers view bookings, inspect day-by-day itineraries, check wallet balances and transaction history, and upload required travel documents (passport / government IDs) to private object storage.
- **Admin Dashboard**: Operations console for managing enquiry tickets and follow-up tags, performing manual payment verification (`Pending Payment Verification` → `Verified`), crediting/adjusting customer wallets, reviewing/approving uploaded passports/IDs, editing packages/CMS content, and managing legal pages (including a `/terms-and-conditions` placeholder route).
- **Support & Contact Flows**: Multi-channel support touchpoints including dedicated contact forms, direct WhatsApp deep links (`https://wa.me/9173736405`), ticket status lookup, and AI-to-human handoff.

---

## 2. Folder & Responsibility Boundaries

To maintain clean separation of concerns between the web application and AI/automation workflows, responsibilities are partitioned as follows:

```text
holidayseasons.in/
├── ARCHITECTURE.md
├── .env.example
├── .gitignore
├── prisma/                       # Database schema, migrations, seed scripts
│   ├── schema.prisma
│   └── seed.ts
├── src/
│   ├── app/                      # Next.js App Router pages, layouts & REST API routes
│   │   ├── (public)/             # Storefront, package detail, contact, /terms-and-conditions
│   │   ├── (auth)/               # Sign-in, sign-up, session flows
│   │   ├── portal/               # Customer Portal (bookings, itineraries, wallet, documents)
│   │   ├── admin/                # Admin Dashboard (tickets, payments, wallets, docs, CMS)
│   │   └── api/                  # Shared REST API route handlers
│   │       ├── tickets/
│   │       │   ├── create/route.ts
│   │       │   └── update/route.ts
│   │       ├── packages/
│   │       │   └── cheapest/route.ts
│   │       ├── chat/route.ts
│   │       └── voice-webhook/route.ts
│   ├── components/               # Reusable UI components
│   │   ├── ui/                   # Design system primitives (buttons, cards, modals, badges)
│   │   ├── layout/               # Header, footer, navigation, WhatsApp floating CTA
│   │   ├── chat/                 # Embedded AI Chatbot widget & message UI
│   │   ├── portal/               # Itinerary timeline, wallet ledger, document uploader
│   │   └── admin/                # Ticket table, follow-up tag controls, payment verifier, CMS forms
│   └── lib/                      # Shared server & client utilities
│       ├── db.ts                 # Prisma / DB client singleton
│       ├── auth.ts               # Authentication & RBAC (CUSTOMER / ADMIN)
│       ├── storage.ts            # S3-compatible private document storage helper
│       ├── payments/             # PaymentProvider interface + manual implementation
│       └── ai/                   # Thin adapter/exports bridging API routes to AI modules
└── ai-agents/                    # AI agents, prompts, tool schemas & Google Sheets sync
    ├── prompts/                  # System prompts for Chatbot & Voice Agent
    ├── tools/                    # Tool definitions & handlers (create/update ticket, cheapest pkg)
    ├── agents/                   # Claude orchestration loops for chat & voice transcripts
    └── sheets/                   # Google Sheets API client & Ticket_ID in-place upsert sync
```

### Ownership & Boundary Rules

| Layer | Directory | Responsibilities | Must Not Do |
| --- | --- | --- | --- |
| **Web, Auth, Portals & DB** | `src/app/`, `src/components/`, `prisma/`, `src/lib/{db,auth,storage,payments}` | UI rendering, responsive layouts, authentication/RBAC, customer portal, admin dashboard, CMS, `/terms-and-conditions`, Prisma models, REST route handlers, file storage, manual payment verification. | Hardcode LLM prompts or duplicate Google Sheets column mapping logic inside UI components. |
| **AI Agents & Sheets Sync** | `ai-agents/` (and thin re-exports in `src/lib/ai/`) | Claude client orchestration, chatbot & voice agent system prompts, tool-calling schemas, ticket extraction/normalization, best-rate query tool execution, and Google Sheets row creation/in-place updates. | Bypass REST/service-layer validation or mutate database tables directly without going through shared service functions/API contracts. |

---

## 3. Core Database Entities

All primary application state is stored in a relational database (PostgreSQL recommended via Prisma).

### Entity Summary

1. **`User`**
   - `id` (UUID, PK), `email` (unique), `phone` (optional, indexed), `name`, `passwordHash` (or OAuth provider ref), `role` (`CUSTOMER` | `ADMIN`), `createdAt`, `updatedAt`.
   - Relations: has one `Wallet`, has many `Booking`, `Document`, `Ticket` (optional link).

2. **`Package`**
   - `id` (UUID, PK), `slug` (unique), `title`, `destination` (indexed), `durationDays`, `durationNights`, `basePrice` (Decimal/Int in minor units), `currency` (default `"INR"`), `bestRateAssurance` (Boolean), `inclusions` (JSON/String[]), `exclusions` (JSON/String[]), `highlights` (JSON/String[]), `coverImageUrl`, `isPublished` (Boolean), `createdAt`, `updatedAt`.
   - Relations: has many `Booking`, optional template `ItineraryDay` items.

3. **`Ticket`**
   - `id` (UUID, PK), `ticketId` (unique human-readable ID, e.g., `HS-2026-0001`), `channel` (`WEB_CHAT` | `VOICE_AGENT` | `WEB_FORM` | `WHATSAPP` | `ADMIN`), `customerName`, `phoneWhatsApp`, `destination`, `travelDates`, `travelTimeDuration`, `budget`, `pax` (Int/String), `status` (`NEW` | `IN_PROGRESS` | `QUOTED` | `CONVERTED` | `CLOSED`), `followUpTag` (e.g., `HOT_LEAD`, `CALLBACK_REQUESTED`, `AWAITING_DATES`, `PRICE_SENSITIVE`, `FOLLOW_UP_24H`, `PAYMENT_PENDING`, `CLOSED_WON`, `CLOSED_LOST`), `notes` (Text), `userId` (nullable FK → `User`), `sheetRowNumber` (nullable Int for fast in-place Sheets updates), `createdAt`, `updatedAt`.

4. **`Booking`**
   - `id` (UUID, PK), `bookingRef` (unique, e.g., `HSB-2026-0001`), `userId` (FK → `User`), `packageId` (FK → `Package`), `ticketId` (nullable FK → `Ticket`), `travelStartDate`, `travelEndDate`, `paxCount`, `totalAmount`, `paidAmount`, `currency` (default `"INR"`), `bookingStatus` (`DRAFT` | `CONFIRMED` | `CANCELLED` | `COMPLETED`), `paymentStatus` (`PENDING_PAYMENT_VERIFICATION` | `VERIFIED` | `FAILED` | `REFUNDED`), `paymentReference` (UTR / bank transfer ref / future gateway txn ID), `paymentVerifiedById` (nullable FK → `User`), `paymentVerifiedAt` (nullable DateTime), `createdAt`, `updatedAt`.
   - Relations: has many `ItineraryDay`, `Document`.

5. **`ItineraryDay`**
   - `id` (UUID, PK), `bookingId` (nullable FK → `Booking`), `packageId` (nullable FK → `Package`), `dayNumber` (Int), `title`, `description` (Text), `activities` (JSON), `mealsIncluded` (String/JSON), `hotelName` (nullable), `transferDetails` (nullable).
   - Supports both default package templates (`packageId`) and customer-customized trip itineraries (`bookingId`).

6. **`Wallet`**
   - `id` (UUID, PK), `userId` (unique FK → `User`), `balance` (Decimal/Int in minor units, default `0`), `currency` (default `"INR"`), `updatedAt`.
   - Relations: has many `WalletTransaction`.

7. **`WalletTransaction`**
   - `id` (UUID, PK), `walletId` (FK → `Wallet`), `type` (`CREDIT` | `DEBIT` | `REFUND` | `PROMO_BONUS`), `amount`, `description`, `referenceId` (nullable booking/payment ref), `createdById` (nullable FK → `User` for admin adjustments), `createdAt`.

8. **`Document`**
   - `id` (UUID, PK), `userId` (FK → `User`), `bookingId` (nullable FK → `Booking`), `docType` (`PASSPORT` | `AADHAAR` | `PAN` | `VISA` | `PAYMENT_RECEIPT` | `OTHER`), `fileName`, `storageKey` (private object key in bucket), `mimeType`, `fileSizeBytes`, `verificationStatus` (`PENDING` | `APPROVED` | `REJECTED`), `reviewNotes` (nullable), `uploadedAt`, `reviewedAt` (nullable).

---

## 4. Payment Verification Workflow & Gateway Abstraction

### Current Workflow (Manual Admin Approval)

1. A customer submits a booking and pays offline (UPI / bank transfer / WhatsApp-confirmed payment link) and optionally uploads a payment receipt or submits a UTR/reference number.
2. The booking is created with `paymentStatus = "PENDING_PAYMENT_VERIFICATION"` (displayed as **`Pending Payment Verification`**).
3. An admin inspects the booking, UTR/reference, and receipt in the Admin Dashboard.
4. Upon confirmation, the admin approves the payment, transitioning `paymentStatus` from **`Pending Payment Verification` → `Verified`** (`VERIFIED`), recording `paymentVerifiedById` and `paymentVerifiedAt`, and updating `bookingStatus` to `CONFIRMED`.

### Extensible `PaymentProvider` Interface Stub

All payment initiation, verification, and webhook handling go through a provider interface so a live gateway (e.g., Razorpay, Stripe, Cashfree) can be plugged in later via `PAYMENT_GATEWAY_PROVIDER` without rewriting booking logic.

```ts
// src/lib/payments/provider.ts
export type PaymentVerificationState =
  | "PENDING_PAYMENT_VERIFICATION"
  | "VERIFIED"
  | "FAILED"
  | "REFUNDED";

export interface CreatePaymentIntentInput {
  bookingId: string;
  amount: number; // Minor currency units (e.g., paise)
  currency: string;
  customerEmail: string;
  customerPhone?: string;
  metadata?: Record<string, string>;
}

export interface CreatePaymentIntentResult {
  provider: string;
  providerOrderId: string;
  status: PaymentVerificationState;
  checkoutUrl?: string;
  instructions?: string; // Used by ManualPaymentProvider (UPI/bank instructions)
}

export interface VerifyPaymentInput {
  bookingId: string;
  paymentReference: string;
  verifiedByAdminId?: string;
  providerPayload?: Record<string, unknown>;
}

export interface VerifyPaymentResult {
  status: PaymentVerificationState;
  verifiedAt?: Date;
  providerTransactionId?: string;
}

export interface PaymentProvider {
  readonly name: string; // e.g., "manual" | "razorpay" | "stripe"
  createPaymentIntent(
    input: CreatePaymentIntentInput
  ): Promise<CreatePaymentIntentResult>;
  verifyPayment(input: VerifyPaymentInput): Promise<VerifyPaymentResult>;
  handleWebhook?(
    rawBody: string,
    signature: string
  ): Promise<VerifyPaymentResult | null>;
}
```

- **Default implementation (`PAYMENT_GATEWAY_PROVIDER="manual"`)**: `ManualPaymentProvider` returns `PENDING_PAYMENT_VERIFICATION` with bank/UPI instructions on `createPaymentIntent`, and transitions to `VERIFIED` when invoked by an authenticated Admin action.
- **Future gateway implementation**: Implement `RazorpayPaymentProvider` or `StripePaymentProvider` behind the same `PaymentProvider` contract and select via factory on `PAYMENT_GATEWAY_PROVIDER`.

---

## 5. Shared REST API Routes & Contracts

All routes return JSON with standard HTTP status codes and a consistent error shape:

```json
{
  "ok": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable error description"
  }
}
```

### 5.1 `POST /api/tickets/create`

Creates a new enquiry ticket in the database and appends a synchronized row to Google Sheets.

- **Request Body**:
  ```json
  {
    "channel": "WEB_CHAT",
    "customerName": "Aarav Sharma",
    "phoneWhatsApp": "+919876543210",
    "destination": "Bali",
    "travelDates": "2026-05-10 to 2026-05-16",
    "travelTimeDuration": "6 Nights / 7 Days",
    "budget": "INR 1,20,000",
    "pax": 2,
    "followUpTag": "HOT_LEAD",
    "notes": "Looking for honeymoon villa with private pool."
  }
  ```
- **Response (`201 Created`)**:
  ```json
  {
    "ok": true,
    "data": {
      "ticketId": "HS-2026-0042",
      "status": "NEW",
      "followUpTag": "HOT_LEAD",
      "sheetsSynced": true,
      "createdAt": "2026-04-01T10:15:00.000Z"
    }
  }
  ```

### 5.2 `PATCH /api/tickets/update` (or `POST /api/tickets/update`)

Updates an existing enquiry ticket in-place in the database and updates the matching `Ticket_ID` row in Google Sheets (never creating duplicate rows). Supports partial updates from AI agents (when a traveler shares missing details mid-conversation) and Admin Dashboard actions (status/tag/note edits).

- **Request Body**:
  ```json
  {
    "ticketId": "HS-2026-0042",
    "destination": "Bali & Nusa Penida",
    "travelDates": "2026-05-12 to 2026-05-18",
    "travelTimeDuration": "6 Nights / 7 Days",
    "budget": "INR 1,35,000",
    "pax": 2,
    "status": "IN_PROGRESS",
    "followUpTag": "CALLBACK_REQUESTED",
    "notes": "Customer requested WhatsApp quote before 6 PM IST."
  }
  ```
- **Response (`200 OK`)**:
  ```json
  {
    "ok": true,
    "data": {
      "ticketId": "HS-2026-0042",
      "status": "IN_PROGRESS",
      "followUpTag": "CALLBACK_REQUESTED",
      "sheetsSynced": true,
      "lastUpdated": "2026-04-01T10:24:12.000Z"
    }
  }
  ```

### 5.3 `GET /api/packages/cheapest`

Returns the lowest-priced published package(s) matching optional filters to power Best-Rate Assurance badges, storefront widgets, and AI agent price queries.

- **Query Parameters**:
  - `destination` (optional, string — case-insensitive match)
  - `maxBudget` (optional, number)
  - `durationDays` (optional, number)
  - `limit` (optional, number, default `3`, max `10`)
- **Response (`200 OK`)**:
  ```json
  {
    "ok": true,
    "data": {
      "packages": [
        {
          "id": "pkg_01",
          "slug": "bali-getaway-5n6d",
          "title": "Bali Getaway 5N/6D",
          "destination": "Bali",
          "durationDays": 6,
          "durationNights": 5,
          "basePrice": 42999,
          "currency": "INR",
          "bestRateAssurance": true
        }
      ]
    }
  }
  ```

### 5.4 `POST /api/chat`

Handles messages from the embedded AI Chatbot widget, invokes Claude with Holiday Seasons tools (`get_cheapest_packages`, `create_ticket`, `update_ticket`), and returns the assistant reply along with any created/updated `ticketId`.

- **Request Body**:
  ```json
  {
    "sessionId": "chat_sess_98123",
    "ticketId": "HS-2026-0042",
    "messages": [
      { "role": "user", "content": "What is the cheapest Bali package for 2 adults in May?" }
    ]
  }
  ```
- **Response (`200 OK`)**:
  ```json
  {
    "ok": true,
    "data": {
      "sessionId": "chat_sess_98123",
      "reply": "Our best-rate Bali Getaway (5N/6D) starts at INR 42,999 per person with best-rate assurance...",
      "ticketId": "HS-2026-0042",
      "suggestedActions": ["Talk on WhatsApp", "View Bali Getaway 5N/6D"]
    }
  }
  ```

### 5.5 `POST /api/voice-webhook`

Receives real-time tool-call or post-call webhook events from the AI Voice Agent telephony provider, extracts structured enquiry details, creates or updates the ticket via the ticket service, and syncs to Google Sheets.

- **Request Body** (normalized webhook payload):
  ```json
  {
    "event": "call.completed",
    "callId": "call_abc123",
    "callerPhone": "+919876543210",
    "ticketId": null,
    "transcript": "Caller asked for a 5-day Dubai family trip for 4 people...",
    "extractedFields": {
      "customerName": "Priya Nair",
      "destination": "Dubai",
      "travelDates": "2026-06-15 to 2026-06-20",
      "travelTimeDuration": "5 Nights / 6 Days",
      "budget": "INR 2,50,000",
      "pax": 4,
      "followUpTag": "CALLBACK_REQUESTED",
      "notes": "Interested in Desert Safari and Burj Khalifa tickets."
    }
  }
  ```
- **Response (`200 OK`)**:
  ```json
  {
    "ok": true,
    "data": {
      "callId": "call_abc123",
      "ticketId": "HS-2026-0043",
      "action": "created",
      "sheetsSynced": true
    }
  }
  ```

---

## 6. Google Sheets Ticket Sync Schema

The enquiry tracker spreadsheet acts as a live operational view synced from the application whenever `/api/tickets/create` or `/api/tickets/update` succeeds.

### Column Order (A through N)

| Col | Column Header | Type / Format | Description |
| --- | --- | --- | --- |
| A | `Ticket_ID` | String (Unique Key) | Immutable ticket identifier (e.g., `HS-2026-0042`) used for in-place row lookup. |
| B | `Timestamp` | ISO-8601 / IST String | Original ticket creation timestamp. |
| C | `Channel` | Enum String | Source channel (`WEB_CHAT`, `VOICE_AGENT`, `WEB_FORM`, `WHATSAPP`, `ADMIN`). |
| D | `Customer_Name` | String | Traveler's full name. |
| E | `Phone_WhatsApp` | String (E.164) | Customer phone / WhatsApp number. |
| F | `Destination` | String | Desired destination(s). |
| G | `Travel_Dates` | String | Preferred travel date range or month. |
| H | `Travel_Time_Duration` | String | Trip duration or preferred departure window (e.g., `5N/6D`). |
| I | `Budget` | String | Stated budget and currency. |
| J | `Pax` | String / Number | Number of travelers (e.g., `2 Adults, 1 Child` or `4`). |
| K | `Status` | Enum String | Current lifecycle state (`NEW`, `IN_PROGRESS`, `QUOTED`, `CONVERTED`, `CLOSED`). |
| L | `Follow_Up_Tag` | Enum String | Actionable follow-up classification (`HOT_LEAD`, `CALLBACK_REQUESTED`, `AWAITING_DATES`, `PRICE_SENSITIVE`, `FOLLOW_UP_24H`, `PAYMENT_PENDING`, `CLOSED_WON`, `CLOSED_LOST`). |
| M | `Notes` | Text | Summary of requirements, AI transcript highlights, or agent follow-up remarks. |
| N | `Last_Updated` | ISO-8601 / IST String | Timestamp of the most recent update synced to this row. |

### Sync Behavior

- **Create**: Appends a new row with columns `A:N` and stores the returned row index (`sheetRowNumber`) on the `Ticket` record.
- **In-Place Update**: Looks up the row by `Ticket_ID` (verifying `sheetRowNumber` first, falling back to a column `A` scan if rows were manually sorted/shifted) and updates columns `C:N` in place while preserving `Ticket_ID` and original `Timestamp`.
- **Resilience**: Primary database writes are authoritative; if the Google Sheets API experiences transient errors, the API logs the sync failure for retry without losing the customer enquiry.

---

## 7. Security, Privacy & Legal Notes

- **Secrets Management**: Never commit `.env`, `.env.local`, or Google service account JSON files; configure credentials strictly through environment variables (see `.env.example`).
- **Sensitive Documents**: Uploaded passports and government IDs are stored in a private object storage bucket and served exclusively via short-lived signed URLs after verifying `User` ownership or `ADMIN` role.
- **Legal Placeholder**: A `/terms-and-conditions` route is reserved in the public app router and manageable via the Admin CMS so final legal copy can be published without code deployments.
