# Getting Started

How to create an account, sign in, and recover/reset a password on TradeNext — plus how to **link your Telegram account** so alerts and recommendations reach you in chat.

TradeNext uses an **admin-moderated join flow**: there is no open self-signup. You request access, an administrator approves you, and you then receive the default password (set via the `DEFAULT_PASSWORD` environment variable — never hardcoded). Password resets work the same way: you request, an admin approves, and the temporary password is handed to you.

## 1. Join (request access)

1. Go to the live site → **Sign In** → **Join Now**, or open `/auth/join` directly.
2. Fill in your **Full Name**, **Email Address**, optional **Mobile**, and a short note on why you want to join.
3. Submit — your request lands in the admin queue as a `JoinRequest`.

![Join request form](images/08-join.png)

- Your request status stays **Pending** until an admin approves or rejects it.
- You will be notified in-app (and best-effort via Telegram/email if linked) when a decision is made.
- **Approved** → your account is created with `isVerified: true` and the password from the `DEFAULT_PASSWORD` env var. An admin shares the temporary password with you — the app never shows it to you directly (and it never appears in the repo).

## 2. Sign in

Open `/auth/signin` (or **Sign In** in the header):

![Sign in](images/07-signin.png)

- Enter your **Email** + **Password**.
- Approved join-request users can log in immediately — there is no extra "email verification" gate.
- Demo sandbox credentials (public, for trying the live site):
  - Demo: `demo@tradenext6.app` / `demo123`
  - Admin: `admin@tradenext6.app` / `admin123`

> New users: after approval you should **change to your own password guidance** — the temporary default password is shared with you by an admin; treat it as first-use only.

## 3. Forgot / reset password

If you can't sign in, click **Forgot password?** on the sign-in page, or open `/auth/password-reset`:

![Reset password request](images/09-password-reset.png)

1. Enter your **Email Address** (and optionally a reason for the admin).
2. Submit — the request is **anti-enumeration** (you always get the same "request received" response, whether or not the email exists) and deduped per email (one pending request at a time).
3. An admin reviews your request in **Admin → Users → Password Resets** and approves/rejects it.
4. On approval your sessions are invalidated, a new temporary password is set (from `DEFAULT_PASSWORD`), and the admin gives you the temporary password — then you sign in with it.

## 4. Link Telegram

The Telegram bot is **@tradenext6Bot**. Linking your chat lets TradeNext deliver alerts, daily recommendations, and IPO/events info straight to your Telegram.

1. Open Telegram and message **@tradenext6Bot** → send `/start`. The bot replies with your **Chat ID** (also available via `/chatid`).
2. On the website go to **Alerts → Telegram Bot** tab (or **Profile → Telegram Notifications**), paste your Chat ID, and verify.
3. Once linked, commands like `/daily-recommendations`, `/ipo <SYMBOL>`, `/ipo-analysis <SYMBOL>`, and `/events` work with your data; alerts route to your chat.

> Unlinked users can still use the public read-only commands (`/daily-recommendations`, `/ipo`, `/events`) — but personal commands like `/alerts` require linking.

## Sources

- `app/auth/signin/page.tsx`, `app/auth/join/page.tsx`, `app/auth/password-reset/page.tsx`
- `app/api/auth/password-reset/route.ts`, `app/api/admin/password-reset-requests/`
- `lib/services/notificationService.ts`
- `lib/services/telegramBotService.ts`
- `prisma/schema.prisma` → `JoinRequest`, `PasswordResetRequest` models
