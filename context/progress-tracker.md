# Progress Tracker

Update this file after every meaningful application implementation change. Documentation-only maintenance should be noted only when it changes how future work should proceed.

---

## Current Status

**Phase:** Dependency compatibility and deployment readiness

**Last completed:** The visible footer newsletter form now uses the same invisible Turnstile check as dynamic forms. It verifies a visitor in the background after Subscribe, and `/api/emails` blocks any missing or failed token before creating a Resend contact or sending either newsletter email. What We Do Categories now offers `double bottom padding`, which keeps normal top spacing while doubling the normal bottom space. Its category slider is clipped to its content bleed and shows one complete card plus a partial next card on tablet/desktop, with a 640px copy cap, responsive 16:9 bottom-aligned image areas, list-to-paragraph spacing, and protected space beneath cards for their shadows. Text Block has an optional reusable `Anchor ID` for direct deep links, with fixed-header scroll clearance. Hero includes a `Text Block` variation that preserves the earlier Text Block presentation for page introductions. The regular Text Block now uses the Heading-and-Text scale: H2 remains `xl`; H3 uses `md` with `max-w-xl` and an extra 5px of bottom spacing; H4 uses `sm` with `max-w-xl`; H5/H6 use `xs` with `max-w-lg`; and all lower heading levels use compact heading-to-paragraph spacing. Text Block and Video Block use the standard per-slice `Padding` control, offering normal, smaller, none, no-top, and no-bottom spacing. Video Block supports YouTube and Canva through one source field; Canva uses its native lazy-loaded `watch` player. The default Heading and Text variation aligns an initial H3 with its paired heading. Production Prismic reads use `cache: "no-store"`; and the Page Builder slice simulator permits framing only from `https://discoverandgrow2025.prismic.io` while all other routes keep frame protection.
**Next:** Push/sync the updated category models to Prismic, add a Text Block plus one slider slice per desired category, replace the existing `what_we_do` post content, publish/revalidate, then continue deployment hardening.

**Recent UI fix:** The mobile footer legal/copyright row now removes redundant inner horizontal padding so its text and document links align with the footer bio; desktop padding remains unchanged.

**Recent UI fix:** The mobile What We Do category carousel now uses the full content width, hides the side arrows, shows a clipped partial next card as the swipe affordance, and lets each card fit its own content; tablet/desktop slider behavior remains unchanged.

**Recent UI fix:** The closed mobile navigation drawer now parks 4rem past the right edge instead of 0.75rem, so its 40px shadow no longer bleeds a gray fade along the right edge of every mobile page; the open drawer's look and slide animation are unchanged.

---

## Project Foundation

- [x] Next.js App Router public website exists.
- [x] Prismic client is centralized in `src/prismicio.ts`.
- [x] Slice Machine config exists in `slicemachine.config.json`.
- [x] Prismic custom types exist under `customtypes`.
- [x] Shared slice components exist under `src/slices`.
- [x] Generated slice component map exists at `src/slices/index.ts`.
- [x] Global brand tokens exist in `src/app/globals.css`.
- [x] Header and footer are sourced from Prismic `settings`.
- [x] Stripe donation routes and donation slice exist.
- [x] Resend email templates and email routes exist.
- [x] Donation acknowledgments include the donor and gift summary, Stripe receipt/invoice link, nonprofit language, and duplicate-delivery protection.
- [x] Newsletter welcome and owner-notification emails use the established Discover and Grow email branding.
- [x] Dynamic forms support visible or invisibly executed Turnstile verification and rate limiting.
- [x] Dynamic forms send branded owner notifications and submitter thank-you emails, with a default thank-you response when the slice copy is blank.
- [x] Newsletter signups are stored as Resend Contacts in a dedicated campaign segment.
- [x] Newsletter signups require invisible Turnstile verification before Resend contact creation or email delivery.
- [x] Next.js is on `15.5.20` with matching `eslint-config-next`.
- [x] `/thank-you` is inside the `(home)` route group while preserving the public `/thank-you` URL.

---

## Context Alignment

- [x] `AGENTS.md` describes this as a Prismic public site, not a Supabase admin boilerplate.
- [x] `project-overview.md` documents actual audiences, routes, content models, and integrations.
- [x] `architecture.md` documents actual folders, stack, data flow, and environment variables.
- [x] `ui-tokens.md` matches current `src/app/globals.css`.
- [x] `ui-rules.md` describes current public-site UI rules.
- [x] `ui-registry.md` lists existing shared components and slices.
- [x] `code-standards.md` matches current App Router, Prismic, and integration boundaries.
- [x] `library-docs.md` matches installed package versions and active integrations.
- [x] `build-plan.md` reflects project-specific follow-up phases.
- [x] Supabase-specific local/snapshot docs were replaced by Prismic-specific context.

---

## In Progress

- None.

---

## Upcoming

- Fix existing lint errors so `npm run lint` can pass.
- Decide whether `next.config.ts` should continue ignoring lint and TypeScript build errors.
- Review remaining `npm audit --omit=dev` findings outside the Next version update.
- Verify `info@discoverandgrow.org` (or configure `DONATION_EMAIL_FROM`) in the production Resend account.
- After the Resend domain is verified, configure `FORMS_EMAIL_FROM` with that sender and remove any `FORM_TEST_RECIPIENT` override so live form thank-you emails reach each submitter.
- After the new Vercel site has a public production URL, add a separate Stripe webhook at `<public-production-origin>/api/webhooks/stripe`, store its signing secret as Vercel's `STRIPE_WEBHOOK_SECRET`, deploy, and run one controlled live donation. Preserve the legacy `https://discoverandgrow.org?give-listener=stripe` endpoint while WordPress/Bluehost remains live.
- Review mobile header/navigation behavior.
- Publish the local Hero slice model update in Prismic and add the supplied home-hero image to the homepage's default Hero variation.

---

## Decisions Made

- Prismic is the primary CMS and content source.
- Supabase is not used by this project.
- Resend Contacts stores newsletter subscribers; Resend Broadcasts will handle future marketing sends and unsubscribe management.
- Context files should be edited in place and kept accurate for the existing site.
- `src/app/globals.css` is the source of truth for brand tokens.
- Generated Prismic files should not be edited manually.

---

## Open Questions

- Should the project add a separate `typecheck` script because builds currently ignore TypeScript errors?
- Should hardcoded color variants in components be normalized into `globals.css` tokens?
