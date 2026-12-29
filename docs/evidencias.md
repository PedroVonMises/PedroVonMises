# Evidências das tecnologias

Cada item aponta para uma linha de código em um repositório público, em um commit fixo. Tecnologias usadas só em projetos privados aparecem no [README](../README.md) marcadas como tal e não podem ser verificadas por aqui.

## Front-end

- **TypeScript**: [`novoimperio/tsconfig.api.json`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/tsconfig.api.json#L10)
- **React 19**: [`novoimperio/package.json`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/package.json#L31)
- **Next.js 16 (App Router)**: [`healthfolio/package.json`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/package.json#L25)
- **Vite**: [`novoimperio/vite.config.ts`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/vite.config.ts#L2)
- **Tailwind CSS 4**: [`healthfolio/src/app/globals.css`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/src/app/globals.css#L1)
- **Radix UI / shadcn**: [`viva-bem-na-estrada/client/src/components/ui/dialog.tsx`](https://github.com/PedroVonMises/viva-bem-na-estrada/blob/e94bb902c9e83a6d468edfacf66a42f29ffdf3c0/client/src/components/ui/dialog.tsx#L2)
- **Motion / Framer Motion**: [`healthfolio/src/components/layout/Header.tsx`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/src/components/layout/Header.tsx#L7)
- **TanStack Query**: [`viva-bem-na-estrada/client/src/main.tsx`](https://github.com/PedroVonMises/viva-bem-na-estrada/blob/e94bb902c9e83a6d468edfacf66a42f29ffdf3c0/client/src/main.tsx#L3)
- **Zustand**: [`healthfolio/src/store/appStore.ts`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/src/store/appStore.ts#L1)
- **Zod**: [`healthfolio/src/lib/validations.ts`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/src/lib/validations.ts#L1)
- **SWR**: [`healthfolio/src/components/sections/Testimonials.tsx`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/src/components/sections/Testimonials.tsx#L7)
- **HTML, CSS e JavaScript sem framework**: [`pedrovonportfolio/site/assets/js/core/reveal.js`](https://github.com/PedroVonMises/pedrovonportfolio/blob/fefe87e25a2bc54da3d15ff89bd73f9ed95866b7/site/assets/js/core/reveal.js#L5)

## Mobile

- **React Native**: [`qual-a-boa/app/app/(tabs)/_layout.tsx`](https://github.com/PedroVonMises/qual-a-boa/blob/ba68a2b7ce27e7e5835d674496d49156cb936af3/app/app/%28tabs%29/_layout.tsx#L2)
- **Expo**: [`qual-a-boa/app/package.json`](https://github.com/PedroVonMises/qual-a-boa/blob/ba68a2b7ce27e7e5835d674496d49156cb936af3/app/package.json#L17)
- **Expo Router**: [`qual-a-boa/app/app/(tabs)/_layout.tsx`](https://github.com/PedroVonMises/qual-a-boa/blob/ba68a2b7ce27e7e5835d674496d49156cb936af3/app/app/%28tabs%29/_layout.tsx#L1)
- **Reanimated**: [`qual-a-boa/app/src/features/ajuda/ConversaScreen.tsx`](https://github.com/PedroVonMises/qual-a-boa/blob/ba68a2b7ce27e7e5835d674496d49156cb936af3/app/src/features/ajuda/ConversaScreen.tsx#L4)
- **MapLibre**: [`qual-a-boa/app/src/features/mapa/VenueMap.tsx`](https://github.com/PedroVonMises/qual-a-boa/blob/ba68a2b7ce27e7e5835d674496d49156cb936af3/app/src/features/mapa/VenueMap.tsx#L3)

## Back-end e dados

- **Node.js em Vercel Functions**: [`novoimperio/api/checkout/create.ts`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/api/checkout/create.ts#L75)
- **PostgreSQL com Row Level Security**: [`qual-a-boa/supabase/migrations/0003_rls.sql`](https://github.com/PedroVonMises/qual-a-boa/blob/ba68a2b7ce27e7e5835d674496d49156cb936af3/supabase/migrations/0003_rls.sql#L10)
- **Supabase**: [`qual-a-boa/app/src/data/supabaseClient.ts`](https://github.com/PedroVonMises/qual-a-boa/blob/ba68a2b7ce27e7e5835d674496d49156cb936af3/app/src/data/supabaseClient.ts#L2)
- **Supabase Edge Functions**: [`qual-a-boa/supabase/functions/billing-checkout/handler.ts`](https://github.com/PedroVonMises/qual-a-boa/blob/ba68a2b7ce27e7e5835d674496d49156cb936af3/supabase/functions/billing-checkout/handler.ts#L2)
- **Redis (Upstash)**: [`novoimperio/lib/redis.ts`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/lib/redis.ts#L2)
- **Drizzle ORM**: [`viva-bem-na-estrada/drizzle/schema.ts`](https://github.com/PedroVonMises/viva-bem-na-estrada/blob/e94bb902c9e83a6d468edfacf66a42f29ffdf3c0/drizzle/schema.ts#L1)
- **Asaas (Pix e cartão)**: [`novoimperio/api/_lib/gateways/asaas.ts`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/api/_lib/gateways/asaas.ts#L12)
- **Criptografia AES-256-GCM**: [`novoimperio/api/_lib/adminAuth.ts`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/api/_lib/adminAuth.ts#L458)
- **Resend**: [`healthfolio/src/app/actions/contact.ts`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/src/app/actions/contact.ts#L3)

## IA

- **Genkit com Gemini**: [`versevision/src/ai/genkit.ts`](https://github.com/PedroVonMises/versevision/blob/47192fba376803e8ee30c905cf80cb45d851b452/src/ai/genkit.ts#L2)

## Qualidade e entrega

- **Vitest**: [`novoimperio/tests/admin-alerts.test.tsx`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/tests/admin-alerts.test.tsx#L1)
- **Testing Library**: [`novoimperio/tests/admin-alerts.test.tsx`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/tests/admin-alerts.test.tsx#L2)
- **Playwright**: [`novoimperio/playwright.config.ts`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/playwright.config.ts#L1)
- **axe-core (acessibilidade)**: [`novoimperio/tests/e2e/a11y-check.e2e.ts`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/tests/e2e/a11y-check.e2e.ts#L1)
- **MSW**: [`healthfolio/tests/mocks/handlers.ts`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/tests/mocks/handlers.ts#L1)
- **GitHub Actions**: [`novoimperio/.github/workflows/ci.yml`](https://github.com/PedroVonMises/novoimperio/blob/d6b1d659d3d90d203be7d195dc175f4442ae957d/.github/workflows/ci.yml#L99)
- **Lighthouse CI**: [`healthfolio/.github/workflows/lighthouse.yml`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/.github/workflows/lighthouse.yml#L14)
- **CodeQL**: [`healthfolio/.github/workflows/security.yml`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/.github/workflows/security.yml#L32)
- **Gitleaks**: [`healthfolio/.github/workflows/security.yml`](https://github.com/PedroVonMises/healthfolio/blob/83b47ba627e8d3d2e04af6362c7b816fcd7fa98b/.github/workflows/security.yml#L40)
