# ENTRE NÓS — Teste de Sintonia para Casais

## Visão Geral
Produto digital de R$ 19,90 que permite casais descobrirem seu nível de sintonia através de um teste interativo.

**Fluxo Principal:**
1. Landing page
2. Checkout (simular por enquanto)
3. Pessoa 1 responde 15 perguntas
4. Link compartilhável para Pessoa 2
5. Pessoa 2 responde (sem ver respostas da Pessoa 1)
6. Comparação automática
7. Resultado com % de sintonia
8. Análise de compatibilidade
9. 7 desafios personalizados
10. Card compartilhável

## Stack
- **Frontend:** Next.js 14, React, TypeScript, Tailwind CSS
- **Backend:** Next.js API Routes
- **Database:** PostgreSQL 16 (via Docker)
- **Payment:** Mercado Pago (integrar depois)
- **Deploy:** Vercel (depois)
- **Docker:** docker-compose para PostgreSQL

## Estrutura de Pastas
```
entre-nos/
├── app/
│   ├── page.tsx                 # Landing page
│   ├── layout.tsx
│   ├── globals.css
│   ├── checkout/
│   │   └── page.tsx
│   ├── quiz/
│   │   ├── page.tsx             # Início do quiz
│   │   ├── [sessionId]/
│   │   │   └── page.tsx         # Quiz para pessoa 1 ou 2
│   │   └── api/
│   │       ├── start/           # POST - criar nova sessão
│   │       ├── answer/          # POST - salvar resposta
│   │       └── submit/          # POST - finalizar quiz
│   └── results/
│       └── [resultId]/
│           └── page.tsx         # Página de resultado
├── components/
│   ├── QuizForm.tsx
│   ├── ResultCard.tsx
│   ├── ShareCard.tsx
│   └── ChallengesList.tsx
├── lib/
│   ├── db.ts                    # Supabase client
│   ├── utils.ts
│   ├── questions.ts             # Perguntas do quiz
│   └── scoring.ts               # Lógica de compatibilidade
└── package.json
```

## Database Schema (Supabase)

### couples
- id (UUID, PK)
- couple_name (text)
- person1_id (UUID, FK)
- person2_id (UUID, FK)
- score (integer, 0-100)
- created_at (timestamp)

### participants
- id (UUID, PK)
- couple_id (UUID, FK)
- name (text)
- email (text)
- person_number (1 or 2)
- created_at (timestamp)

### answers
- id (UUID, PK)
- couple_id (UUID, FK)
- participant_id (UUID, FK)
- question_id (integer)
- answer (text)
- created_at (timestamp)

### results
- id (UUID, PK)
- couple_id (UUID, FK)
- compatibility_score (integer)
- matched_areas (text[])
- divergent_areas (text[])
- created_at (timestamp)

## Perguntas (versão inicial)
1. Qual seria a viagem perfeita para vocês?
2. Quem pede desculpas primeiro?
3. Qual foi o momento mais marcante do relacionamento?
4. O que seu parceiro mais gostaria de mudar na rotina?
5. Qual presente deixaria seu parceiro mais feliz?
6. Quem sente mais ciúmes?
7. Qual programa representa o encontro perfeito?
8. O que está faltando vocês fazerem juntos?
9. Qual sonho vocês ainda não contaram para ninguém?
10. Quem conhece melhor os pequenos detalhes do outro?
11. Como vocês resolvem brigas?
12. Qual é o maior medo de cada um no relacionamento?
13. Em qual situação se sentem mais próximos?
14. O que vocês gostariam que o parceiro compreendesse melhor?
15. Qual é o superpoder do seu parceiro?

## MVP Scope
- [x] Estrutura do projeto
- [ ] Landing page
- [ ] Checkout (button → próxima etapa por enquanto)
- [ ] Formulário da Pessoa 1
- [ ] Link compartilhável
- [ ] Formulário da Pessoa 2
- [ ] Lógica de compatibilidade
- [ ] Página de resultado
- [ ] 7 desafios personalizados
- [ ] Card para compartilhar (imagem)
- [ ] Testes

## Timeline
- **Semana 1:** Landing + Checkout + Formulários
- **Semana 2:** Lógica de compatibilidade + Resultado
- **Semana 3:** Refinamento + Design + Teste A/B
