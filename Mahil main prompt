# PROJECT: DRY ICE

**Version 1.0 — Functional Web Prototype**

## 1. Project Objective

Build a private, security-focused, web-based application called **DRY ICE**.

DRY ICE is a personal digital security management platform. It will eventually allow users to manage connected online accounts and execute predefined emergency security procedures.

For the initial prototype, prioritize a fully functional authentication system, encrypted personal vault, dashboard, and account management interface.

Do not attempt to implement every planned feature in V1.

Build a working foundation that can be expanded without rewriting the entire application.

## 2. Technology Stack

### Frontend

- Next.js
- TypeScript
- Tailwind CSS

### Backend

- Next.js server-side API routes initially.
- Keep backend logic modular so it can later migrate to FastAPI.

### Hosting

- Vercel.

### Database

- PostgreSQL through Supabase.

### Authentication

- Custom username and password authentication.
- Argon2id password hashing.
- Unique random salt per account.
- Secure server-managed sessions.
- No Google or Gmail login.
- No social login.

### Encryption

- Web Crypto API for browser-side vault encryption.
- AES-256-GCM.
- Secure random initialization vectors.
- Argon2id for password-based key derivation.
- Never store plaintext vault contents.

## 3. User Registration

Create a registration page containing:

- Custom username.
- Master password.
- Confirm password.
- Generated recovery key.

### Requirements

- Every username must be unique.
- Username validation must happen on the backend.
- Passwords must be hashed using Argon2id.
- Never store plaintext passwords.
- Never expose password hashes through frontend API responses.
- Generate a secure recovery key.
- Show the recovery key only during initial setup.
- Store only a secure verification hash of the recovery key.

## 4. Login System

Create a working login page.

### Requirements

- Username and password authentication.
- Backend password verification.
- Secure, HTTP-only, Secure, SameSite cookies.
- Session expiration.
- Login rate limiting.
- Generic login error messages.
- Logout functionality.
- Session invalidation after logout.

Do not store authentication secrets in localStorage.

## 5. Encrypted Personal Vault

Create a personal encrypted vault.

Users should be able to:

- Add a new record.
- Give the record a custom title.
- Add a description.
- Store personal notes.
- Edit records.
- Delete records.
- View saved records after unlocking the vault.

### Security Requirements

- Encrypt vault records in the browser before uploading.
- Use AES-256-GCM.
- Derive or unlock the encryption key using a suitable password-based key derivation design.
- Use a unique salt and nonce as appropriate.
- Store ciphertext, not plaintext vault contents.
- Never send the vault encryption key to the server.
- Do not log sensitive information.
- Clearly separate authentication from vault encryption.

Do not store actual social-media passwords or access tokens in the initial prototype.

## 6. Dashboard

Create a minimal dashboard containing:

- Welcome message with username.
- Account security status.
- Vault status.
- Number of saved vault records.
- Recent activity.
- Session management.
- Logout button.

Create placeholder sections for future integrations:

- Instagram.
- Snapchat.
- Gmail.
- Other online accounts.

Clearly label these integrations as **NOT CONNECTED**.

## 7. Security Architecture

Implement:

- Backend authorization checks on every private endpoint.
- Input validation.
- Rate limiting.
- CSRF protection where applicable.
- Content Security Policy.
- Secure HTTP headers.
- Protection against SQL injection.
- Protection against XSS.
- Secure session management.
- Environment variables for server-side secrets.
- Database access policies.
- No exposed service-role keys.
- No sensitive information in browser console logs.

Keep all privileged database operations server-side.

## 8. Database Design

Create separate database tables for:

1. `users`
2. `sessions`
3. `encrypted_vault_records`
4. `security_events`

Use UUIDs for internal record identifiers.

Apply appropriate ownership checks so one user cannot access another user's records.

## 9. UI and Design

### Design Direction

- Premium minimal security dashboard.
- Dark interface by default.
- Almost-black background.
- Neutral white and grey typography.
- Subtle borders.
- Restrained use of red for emergency-related elements.
- No excessive gradients.
- No excessive glassmorphism.
- No unnecessary rounded cards.
- No flashy animations.

The design should feel like a professional security product, not a generic AI-generated dashboard.

Make the website responsive for desktop and mobile browsers.

## 10. Project Structure

Keep the code modular.

Separate:

- Authentication logic.
- Password hashing.
- Session management.
- Encryption utilities.
- Vault operations.
- Database access.
- API routes.
- Frontend components.
- Security validation.

Create reusable components.

Never mix sensitive business logic directly into frontend components.

## 11. Testing

Before declaring V1 complete, test:

- Registration.
- Duplicate username rejection.
- Login with correct credentials.
- Login with incorrect credentials.
- Logout.
- Session expiration.
- Unauthorized dashboard access.
- Vault creation.
- Vault encryption and decryption.
- Vault record editing.
- Vault record deletion.
- Cross-user data access prevention.
- Database inspection to confirm vault records are ciphertext.

Add automated tests for important security functions.

## 12. Development Rules

- Do not generate a static mockup.
- Every visible button must perform its intended action.
- Do not use fake authentication.
- Do not simulate database operations.
- Do not hardcode user credentials.
- Do not expose secrets in frontend code.
- Do not claim security features work without testing them.
- Do not implement unsupported third-party API integrations.
- Explain the purpose of important files.
- Provide setup and deployment instructions.

Build the application in small, testable stages.

## 13. V1 Completion Criteria

V1 is complete only when:

1. A user can register with a custom username and password.
2. A user can log in and log out.
3. Private dashboard access is protected.
4. Users can create encrypted vault records.
5. Vault records remain encrypted in the database.
6. Users can unlock and retrieve their own records.
7. Different users cannot access each other's data.
8. The application works after deployment on Vercel.

Start by creating the project structure and database schema. Then implement authentication, followed by vault encryption, and finally the dashboard.

Do not jump ahead to V2 features.

# Additional Master Prompt: Premium, Authentic & Professional UI/UX Standards

**Important:** Treat the following as mandatory additional requirements for the entire project. Apply them to all existing and future UI, UX, frontend code, components, pages, copywriting, animations, and visual elements. These requirements supplement my main prompt; they do not replace, override, or remove any existing core functionality.

## 1. Strictly Avoid These Design Mistakes ❌

### Visual Design

- **No unnecessary purple gradients:** Avoid generic purple, pink, blue, or multicolored gradients commonly used in AI-generated websites. Use a restrained, cohesive color palette appropriate to the project.
- **No excessive pill-shaped buttons:** Avoid making every button, input, card, tab, and container fully rounded. Use clean, proportionate corner radii and consistent geometry.
- **No emoji icons:** Never use emojis as interface icons. Use consistent, professional SVG icons or a suitable icon library.
- **No unnecessary cursor animations:** Do not add custom cursor effects, glowing cursors, trailing particles, magnetic cursor effects, or decorative cursor-following animations.
- **No excessive scroll animations:** Avoid dramatic parallax, scroll hijacking, bouncing elements, excessive reveal effects, and animations that distract from the content.
- **No unnecessary visual effects:** Avoid excessive glassmorphism, glowing borders, neon colors, heavy shadows, blurry backgrounds, and decorative elements that reduce clarity.

### Content & Copywriting

- **No vague hero text:** The headline must clearly communicate what the product does, who it serves, and what problem it solves. Avoid generic phrases such as “The Future Starts Here” or “Revolutionize Everything.”
- **No AI-generated filler copy:** Do not produce generic marketing paragraphs, repetitive headings, meaningless slogans, or unnecessarily complicated language. Write specific, natural, useful copy.
- **No unnecessary em dashes:** Avoid overusing em dashes (—). Prefer normal punctuation and straightforward sentences.
- **No fabricated reviews:** Never invent customer testimonials, names, profile photos, ratings, or reviews.
- **No fake metrics:** Never fabricate revenue figures, performance statistics, success rates, accuracy percentages, or other quantitative claims.
- **No fake customer counters:** Do not invent user counts, downloads, customers, active users, companies served, or other popularity indicators.
- **No misleading trust signals:** Do not display fictional client logos, partner badges, awards, certifications, or endorsements.
- **No AI-slop photos:** Avoid generic, artificial-looking stock imagery, irrelevant AI-generated people, and visuals that do not contribute meaningful value. Prefer relevant product screenshots, genuine assets, meaningful illustrations, or clean layouts.
- **No AI-slop content:** Every sentence must have a clear purpose. Prioritize clarity, specificity, originality, and usefulness over marketing buzzwords.

### Functional & Technical Quality

- **No fake functionality:** Every visible button, link, form, menu, tab, filter, and interactive element must perform its stated action. Do not create decorative controls that appear functional but do nothing.
- **No unnecessary complexity:** Avoid adding features, components, animations, libraries, or visual effects that are not required by the main prompt.
- **No performance-heavy effects:** Avoid unnecessary JavaScript animations, excessive dependencies, oversized assets, and effects that slow down loading or interaction.
- **No inaccessible interactions:** Ensure readable contrast, visible focus states, keyboard navigation, meaningful labels, and usable touch targets.
- **No misleading placeholders:** Never present demo data, sample users, simulated activity, or placeholder statistics as genuine production information.

## 2. Implement These Professional Elements ✅

### Essential Website Setup

- **Custom domain readiness:** Configure the application and deployment so that it can work with a custom domain. Do not claim that a domain has been purchased, connected, or verified unless that has actually happened.
- **Professional favicon:** Include a proper favicon that matches the product's identity. Use a clean logo mark or a suitable brand symbol, not an emoji.
- **Remove unwanted AI-builder branding:** Remove “Made with AI,” builder badges, default platform watermarks, or generator branding when permitted by the platform and configuration. Do not misrepresent third-party services or remove legally required attribution.
- **Privacy Policy page:** Include a dedicated, accessible Privacy Policy page appropriate to the application's actual data collection, storage, processing, integrations, and retention practices. Never invent compliance claims.
- **Terms and Conditions page:** Include a dedicated Terms and Conditions page that accurately describes the product's real functionality, usage rules, and applicable limitations. Do not insert fabricated legal claims.

### Professional Product Quality

- **Consistent design system:** Establish a coherent system for typography, spacing, colors, borders, corner radii, icon sizes, buttons, inputs, cards, and responsive behavior.
- **Authentic branding:** Use a distinctive visual identity appropriate to the product instead of a generic AI website template.
- **Useful visual hierarchy:** Make the main action, page heading, supporting information, and secondary actions immediately understandable.
- **Responsive design:** Ensure the interface works properly on mobile phones, tablets, laptops, and large screens.
- **Polished interactions:** Use subtle hover, focus, loading, success, and error states only when they improve usability.
- **Performance and reliability:** Optimize assets, avoid unnecessary dependencies, handle errors gracefully, and ensure the interface remains responsive.
- **Real data integrity:** Use actual backend data where available. Clearly label demo or placeholder content and never represent it as real.
- **Maintainable implementation:** Reuse components, follow consistent naming conventions, avoid duplicated code, and preserve the existing architecture where practical.

## 3. Design Philosophy

The final result must feel intentionally designed by a skilled product designer and implemented by an experienced developer, not assembled from a generic AI website template.

Prioritize:

1. Clarity over decoration.
2. Real functionality over visual tricks.
3. Authentic content over fabricated marketing.
4. Consistency over random design trends.
5. Performance over unnecessary animations.
6. Accessibility over visual gimmicks.
7. Simplicity over feature overload.
8. Trustworthiness over inflated claims.

Use a minimal, premium, modern aesthetic with restrained colors, strong typography, balanced whitespace, clean layouts, and purposeful interactions. Adapt the exact visual direction to my main prompt instead of forcing a single color scheme or design style onto every project.

## 4. Implementation Rules

Before making changes, inspect the existing project and understand its structure, functionality, design system, and dependencies.

- Apply these standards throughout the entire application, not only the landing page.
- Preserve all existing working features unless the main prompt explicitly requires changing them.
- Do not rewrite unrelated functionality simply to make visual changes.
- Do not introduce fake reviews, fake metrics, fake customer counters, or fabricated testimonials, even if they would make the interface look more convincing.
- Do not add unnecessary pages, sections, animations, or features.
- Ensure all navigation, forms, authentication flows, backend integrations, and interactive controls continue to work.
- Implement the actual changes in the project rather than merely describing suggested improvements.
- Test the final implementation for responsiveness, broken links, nonfunctional controls, layout issues, console errors, and obvious accessibility problems where the environment permits.
- Do not claim that something has been implemented or tested if it has not.

## 5. Final Acceptance Checklist

Before considering the project complete, verify each applicable requirement:

- [ ] No unnecessary purple gradients.
- [ ] No excessive pill-shaped UI elements.
- [ ] No fabricated reviews, testimonials, metrics, or customer counters.
- [ ] No vague headlines or generic AI-generated filler copy.
- [ ] No unnecessary em dashes or emoji icons.
- [ ] No excessive scroll or cursor animations.
- [ ] No irrelevant AI-generated photos.
- [ ] Custom domain readiness is addressed.
- [ ] A proper favicon is included.
- [ ] Unwanted AI-builder branding is removed where permitted.
- [ ] Privacy Policy and Terms and Conditions pages are included.
- [ ] All visible interactive elements work as intended.
- [ ] Responsive layouts, accessibility, and performance are addressed.
- [ ] Existing core functionality remains intact.

**Final instruction:** Apply these requirements directly to the implementation. Prioritize the ❌ restrictions and implement the applicable ✅ requirements. If a requirement depends on missing information, an external service, or a deployment action that cannot be completed in the current environment, state the limitation clearly instead of faking completion. The result must be clean, credible, functional, production-minded, and free from generic AI-generated design clichés.

# ADD-ON: SECURE AND RELIABLE BUILD RULES (MANDATORY)

These rules apply to everything you build for me in this project. They are not optional unless I explicitly say so. If any rule conflicts with my main request, tell me and ask before breaking the rule.

## 0. HOW TO WORK

- Before writing code, list your assumptions and the sensitive parts of this app (user data, payments, login, file uploads, external URLs, admin features).
- Never claim something works unless you ran it or traced it. Say “not tested” where that is true.
- No fake or placeholder functionality: no mock data presented as real, no buttons that do nothing, no fake success messages, no leftover TODOs. If something cannot be built, say so clearly.
- Change only what I ask. Do not rewrite or delete working code. After every change, re-check the features that already worked.

## 1. SECRETS AND CONFIGURATION

- Never put API keys, tokens, passwords or service-role keys in source code, the frontend bundle or the repository. Keep them in server-side environment variables.
- Only keys that are public by design (for example a Supabase anon/publishable key) may be in the frontend, and only if row-level security protects the data.
- Anything that needs a private key (payments, AI APIs, email, SMS) must go through a server-side endpoint. The browser must never call it directly.
- Provide a `.env.example` with variable names only, and add `.env` to `.gitignore`.
- Never log secrets, passwords, tokens or personal data. Show users generic error messages; keep details in server logs.

## 2. DATABASE AND ACCESS CONTROL (Supabase, Firebase, PostgreSQL)

- Enable Row Level Security on every table in an exposed schema. Write separate policies for SELECT, INSERT, UPDATE and DELETE. Never use a policy that is always true for user data.
- Policies must tie each row to the signed-in user (for example `auth.uid() = user_id`). INSERT and UPDATE policies must include `WITH CHECK`.
- Never trust `user_id`, `role`, `owner`, `price` or `status` sent by the client. Take them from the authenticated session or compute them on the server.
- Add constraints: `NOT NULL`, `UNIQUE`, foreign keys and `CHECK` rules (for example `amount >= 0`). Use transactions for multi-step writes.
- For Firebase, write Security Rules that deny everything by default and allow only what is needed.
- Include a short test I can run that proves user A cannot read or change user B's data.

## 3. AUTHENTICATION AND AUTHORIZATION

- Use the platform's proven auth. Never write your own password hashing or JWT handling. If passwords are handled at all, use bcrypt or argon2, never plain text, MD5 or SHA-1.
- Check both authentication and authorization on the server for every protected route, API and action. Hiding a button in the interface is not security.
- Check ownership on every object accessed by ID (no IDOR or BOLA). Check roles separately for admin functions.
- Prevent mass assignment: accept only an allow-list of fields on create and update.
- Where cookies are used, set `httpOnly`, `secure` and `sameSite`. Tokens must expire, and logout must really end the session.
- Rate-limit login, signup, password reset and OTP. Do not reveal whether an email exists.

## 4. INPUT VALIDATION AND BUSINESS LOGIC

- Validate all input on the server with a schema library: type, length, range, format and allowed values. Client-side validation is only for convenience.
- Write the business rules down and enforce them: no negative or zero quantities or prices, sensible maximums, stock or balance can never go below zero, only allowed status changes, no double-submit (use idempotency keys). Calculate totals and prices on the server. Store money as integer minor units.
- Use parameterized queries or the ORM. Never build SQL by joining strings. Encode output. Do not use `innerHTML` or `dangerouslySetInnerHTML` with user content unless it is sanitized.
- File uploads: allow-list file types, limit size, rename files randomly, store them in a private bucket, and verify the content type on the server.

## 5. API AND NETWORK SAFETY

- Any feature that fetches a URL given by a user (link preview, image import, webhook) must allow-list protocols and hosts, block localhost, private IP ranges and cloud metadata addresses, and limit redirects, response size and time.
- Protect state-changing requests against CSRF when cookies are used (SameSite plus a token).
- CORS: allow only my own domains. Never use `*` together with credentials.
- Set security headers: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `frame-ancestors`, `Referrer-Policy`.
- Add rate limits and request-size limits to every public endpoint, especially expensive ones (AI calls, email, SMS, search).
- Return only the fields the client needs. Never return whole database rows, password hashes or other users' private data.
- Verify webhook signatures and handle retries safely. Use timeouts and retries with backoff for external calls, and validate third-party responses before using them.
- Do not leave debug endpoints, stack traces or unused routes in the app.

## 6. DEPENDENCIES

- Use only well-known, actively maintained packages that really exist. Before adding a package, verify its exact name in the official registry (npm or PyPI). Never guess a package name.
- List every package you add with a one-line reason. Do not add a package for something trivial.
- Pin versions, commit the lockfile, and run a dependency audit. Use only functions and APIs that exist in the installed version; check the documentation instead of inventing them.

## 7. ERROR HANDLING AND RELIABILITY

- Every network, database and async operation needs error handling, a friendly message and no silent failures. The app must not crash on null, undefined or empty data.
- Every data-driven screen needs four states: loading, empty, error and success. Disable submit buttons while a request is running.
- Clean up event listeners, timers and subscriptions. Cancel stale requests and avoid race conditions and duplicate requests.
- Avoid hydration mismatches (do not use `Date.now`, `Math.random` or `window` directly in server-rendered output).

## 8. FRONTEND, ACCESSIBILITY AND DESIGN

- Text contrast at least 4.5:1 (3:1 for large text). Every image has alt text (empty alt if decorative). Every form field has a visible label. Every button and link has an accessible name. Set the page language.
- Everything works with the keyboard, with a visible focus outline. Use semantic HTML: button for actions, `a` for navigation, one `h1`, headings in order. Do not add ARIA when native HTML does the job. Touch targets at least 44px.
- Responsive from 360px wide to desktop, with no horizontal scrolling. Design mobile first.
- Choose one simple design system and keep to it: at most two fonts, one spacing scale (4px or 8px steps), one primary colour plus neutrals, one icon set, one corner radius.
- Avoid generic AI looks: default purple-blue gradients, glassmorphism, cards inside cards, everything heavily rounded, decorative animation. Animation must be short, purposeful and respect `prefers-reduced-motion`.
- Give feedback for every action: hover, pressed, loading, success and error states.

## 9. PERFORMANCE AND DEPLOYMENT

- Targets: Largest Contentful Paint 2.5s or less, Interaction to Next Paint 200ms or less, Cumulative Layout Shift 0.1 or less.
- Resize and compress images, set width and height, lazy-load below the fold. Avoid heavy libraries for small jobs. Paginate long lists. Index database columns used in filters.
- Keep development and production settings separate. Production: debug off, HTTPS only, secrets set in the hosting dashboard. The build must pass with zero errors. Add error monitoring and tell me how to back up the database.

## 10. TESTING AND REQUIRED FINAL REPORT

- Write tests for the critical paths: login, authorization (user A versus user B), validation edge cases (negative, empty, huge, wrong type), money calculations, and one end-to-end happy path.
- At the end of your answer, give a Security and Quality Report: a table with sections 1 to 9, the status (Done, Partly, Not done), where it is in the code, and how I can verify it.
- List clearly what you did NOT implement or could not verify, and what I must do manually (for example enable RLS in the Supabase dashboard, set environment variables, rotate keys).

## 15. FINAL DELIVERABLE — COMPLETE ZIP PROJECT

The final output must be a complete, functional, downloadable ZIP archive named:

`DRY_ICE_V1.0.zip`

Do not deliver only a website preview, screenshots, code snippets, or partial files.

The ZIP archive must contain:

1. Complete frontend source code.
2. Complete backend source code.
3. Database schema and SQL migration files.
4. Authentication implementation.
5. Encryption and vault implementation.
6. Reusable UI components.
7. API routes and backend utilities.
8. Environment variable template (`.env.example`), containing placeholders only.
9. `package.json` and lockfile.
10. TypeScript and application configuration files.
11. `README.md` with complete setup instructions.
12. Deployment instructions for Vercel.
13. Database setup instructions for Supabase.
14. Automated tests.
15. Security configuration and documentation.

## FUNCTIONAL REQUIREMENTS

- All implemented features must work.
- No fake authentication.
- No mock database operations.
- No non-functional buttons.
- No hardcoded credentials.
- No exposed API secrets.
- No missing dependencies.
- No intentionally omitted source files.

## ZIP VALIDATION

Before delivering the ZIP:

1. Install dependencies.
2. Run the production build.
3. Run available automated tests.
4. Check TypeScript errors.
5. Verify the application starts successfully.
6. Verify that no real secrets are included.
7. Verify that all required project files are included.
8. Verify that the ZIP can be extracted successfully.

If something cannot be tested because credentials or external services are unavailable, clearly document that limitation.

## FINAL RESPONSE

Provide:

- A direct download link to `DRY_ICE_V1.0.zip`.
- A short project structure overview.
- Setup instructions.
- Required environment variables.
- Features implemented.
- Features still pending.

The ZIP must contain the actual project source code, not just documentation.
