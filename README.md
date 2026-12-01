# 🐶 Find Dogs

Aplicativo mobile **full stack** para **venda, cruzamento e adoção de cães**, que também ajuda tutores a encontrar **clínicas veterinárias e petshops** na sua cidade.

🌐 **Site do app:** https://finddogs.terapeutagb.com
📱 Android e iOS — em breve nas lojas.

> 🔒 Projeto comercial — o código-fonte é privado.
> Este repositório apresenta o app, suas funcionalidades e a arquitetura.
> Posso mostrar o código ao vivo em entrevista.

---

## ✨ Funcionalidades

**Para tutores**
- Anúncios de cães com até 8 fotos, para **venda**, **cruzamento** e/ou **adoção**
- Busca por cidade e raça; detalhes do cão (idade, porte, finalidade, preço)
- Perfil do tutor reunindo todos os seus anúncios
- Contato via WhatsApp liberado só para usuários logados

**Clínicas veterinárias e petshops**
- Perfil do estabelecimento com logo, capa, fotos, serviços e contatos
- Busca por tipo, com localização no mapa e rota

**Conta e segurança**
- Login com e-mail e senha, **Google** e **Apple**
- Recuperação de senha por código enviado por e-mail
- Denúncia de anúncios, bloqueio de usuários e exclusão de conta (políticas do Google Play)

**Pagamentos**
- Cobrança opcional por anúncio via **Pix (Mercado Pago)**, com QR Code, "copia e cola" e confirmação por webhook

---

## 🛠 Tecnologias

| Camada | Stack |
|---|---|
| **App mobile** | React Native, Expo, TypeScript, EAS Build e EAS Update (atualizações OTA) |
| **API** | Node.js, Express, TypeScript, MongoDB + Mongoose, autenticação JWT |
| **Site** | TanStack Start (React + SSR), Tailwind CSS |
| **Infraestrutura** | Vercel (API e site), Vercel Blob (fotos), MongoDB Atlas, Resend (e-mails) |
| **Integrações** | Google Sign-In, Sign in with Apple, Mercado Pago (Pix + webhooks) |

## 🏗 Arquitetura

```
App (React Native/Expo) ──┐
                          ├──► API REST (Node/Express/TS) ──► MongoDB Atlas
Site (TanStack Start) ────┘           │
                                      ├──► Vercel Blob (fotos)
                                      ├──► Resend (e-mails)
                                      └──► Mercado Pago (Pix/webhook)
```

---

## 👨‍💻 Autor

**Gilvan Brasil Duarte** — Desenvolvedor Full Stack (React Native · Node.js · TypeScript)
[LinkedIn](https://www.linkedin.com/in/terapeutagb) · gilvanbrasiloficial@gmail.com
