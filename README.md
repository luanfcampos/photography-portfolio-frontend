# 📷 Photography Portfolio — Frontend

Site de portfólio para fotógrafo, com galeria de trabalhos e um painel administrativo próprio para o fotógrafo publicar e organizar as fotos sem mexer em código. Consome a API do [photography-portfolio-backend](https://github.com/luanfcampos/photography-portfolio-backend).

**Site:** https://luanferreira-two.vercel.app

## 🛠️ Tecnologias

- **React 18** + **Vite**
- **React Router** (rotas públicas e área administrativa)
- **Tailwind CSS v4** + componentes **shadcn/ui** (Radix UI)
- **Framer Motion** para animações
- Deploy do front na **Vercel** e da API no **Render**

## ✨ Funcionalidades

**Site público**
- Portfólio com os trabalhos (álbuns) organizados por categoria
- Página de cada trabalho (`/work/:id`) com galeria e lightbox
- Formulário de contato integrado à API, que encaminha a mensagem por e-mail
- Botão flutuante de WhatsApp

**Painel administrativo** (`/admin/login` → `/admin/dashboard`)
- Login com JWT, guardado no navegador e enviado nas requisições protegidas
- Upload de fotos direto para o Cloudinary, via API
- Criação e gerenciamento de trabalhos e associação das fotos a eles
- Edição e exclusão de fotos
- Resumo com o total de fotos e trabalhos publicados

**Integração com a API**
- Camada única (`src/config/api.js`) que escolhe automaticamente a API local em desenvolvimento e a de produção no build
- Tratamento de erro de conexão, com aviso na tela quando a API está fora do ar

## 🗂️ Estrutura

```
src/
├── components/
│   ├── Portfolio.jsx        # página inicial pública
│   ├── WorkGallery.jsx      # galeria de um trabalho + lightbox
│   ├── Login.jsx            # login do administrador
│   ├── AdminPanel.jsx       # painel
│   ├── WorkManager.jsx      # CRUD de trabalhos
│   ├── PhotoUpload.jsx      # upload de fotos
│   ├── PhotoManager.jsx     # edição/exclusão de fotos
│   └── ui/                  # componentes shadcn/ui
└── config/api.js            # URL da API e helper de requisições
```

## ▶️ Como rodar

```bash
npm install
npm run dev     # usa a API em http://localhost:3001
npm run build
```

Para desenvolver localmente, rode também o [backend](https://github.com/luanfcampos/photography-portfolio-backend).
