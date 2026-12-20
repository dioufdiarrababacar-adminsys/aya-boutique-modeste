# Aya, boutique e-commerce

Boutique en ligne de vêtements modestes (femmes, hommes, enfants) : catalogue, panier, paiement mobile money et carte, back-office admin.

**Site :** https://aya-boutique-modeste.vercel.app (mode test)

**Stack :** Next.js 16, TypeScript, Tailwind CSS, Prisma, PostgreSQL (Neon), PayDunya.

## Lancer

```bash
npm install
cp .env.example .env
npx prisma migrate dev && npm run seed
npm run dev
```
