# ASCEND — Website

Website institucional da ASCEND — Strategic Brand Intelligence by Nivaldo dos Santos.

## Estrutura de ficheiros

```
.
├── index.html          → página principal (todo o site)
├── privacidade.html     → Política de Privacidade
├── termos.html          → Termos de Utilização
├── favicon.svg          → ícone do site
├── robots.txt           → regras para motores de busca
├── sitemap.xml          → mapa do site para SEO
└── .nojekyll             → desactiva o processamento Jekyll no GitHub Pages
```

Todos os links internos usam caminhos relativos (`index.html`, `privacidade.html`, `favicon.svg`...), por isso o site funciona tanto na raiz de um domínio como num subcaminho (ex: `usuario.github.io/ascend/`).

## Como publicar no GitHub Pages

1. **Cria um repositório novo no GitHub** (ex: `ascend-website`). Pode ser público ou privado (Pages funciona em ambos nas contas Pro/Org; em contas gratuitas, só repositórios públicos têm Pages disponível).
2. **Carrega todos os ficheiros desta pasta para a raiz do repositório** — via interface do GitHub ("Add file → Upload files") ou via `git`:
   ```
   git init
   git add .
   git commit -m "Website ASCEND"
   git branch -M main
   git remote add origin https://github.com/teu-username/ascend-website.git
   git push -u origin main
   ```
3. No repositório, vai a **Settings → Pages**.
4. Em "Build and deployment", escolhe **Deploy from a branch**, selecciona a branch **main** e a pasta **/ (root)**, e guarda.
5. Aguarda 1–2 minutos. O site fica disponível em:
   `https://teu-username.github.io/ascend-website/`
6. **(Opcional) Domínio próprio:** se vieres a comprar um domínio (ex: `ascendbrand.ao`), cria um ficheiro `CNAME` na raiz do repositório com o domínio dentro, configura o DNS do domínio a apontar para o GitHub Pages, e activa "Enforce HTTPS" em Settings → Pages.

## Checklist antes de publicar oficialmente

Vários conteúdos foram deixados como **placeholder** (marcados no código com comentários `TODO` ou com etiquetas visuais a roxo-tracejado) e devem ser substituídos por dados reais:

- [ ] **Números da secção "Credibilidade"** (Diagnósticos Realizados, Marcas Desenvolvidas, Projectos Concluídos, Empresas Impactadas) — actualmente são ilustrativos.
- [ ] **Testemunhos e Casos de Estudo** — actualmente têm texto placeholder entre `[parênteses]`.
- [ ] **Link do LinkedIn** — actualmente aponta para `#` (placeholder) na navegação, secção de contacto e rodapé.
- [ ] **Domínio real** — actualizar em `index.html` (`<link rel="canonical">`, tags Open Graph/Twitter), `sitemap.xml` e `robots.txt`. Depois de publicado no GitHub Pages, usa o URL gerado (ou o domínio próprio, se tiveres um).
- [ ] **Imagem Open Graph** (`og:image`) — actualmente aponta para um caminho placeholder; substituir por uma imagem real de 1200×630px.
- [ ] **Botão "Agendar Reunião Estratégica"** — está implementado como um aviso "brevemente disponível" com alternativas de WhatsApp/email. Quando tiveres conta Calendly ou Microsoft Bookings, substitui o bloco marcado com `TODO` no modal de agendamento pelo link/embed real.
- [ ] **Formulário de Diagnóstico Estratégico** — funciona via `mailto:` (abre o cliente de email do utilizador com os dados pré-preenchidos, endereçados a `ascend.byns@hotmail.com`). Está preparada uma função `sendToCRM()` no JavaScript, vazia e pronta para ligares a um CRM real (HubSpot, Pipedrive, RD Station, etc.) ou a um serviço de formulários (Formspree, Web3Forms) quando quiseres automatizar a captação de leads.
- [ ] **Política de Privacidade e Termos de Utilização** — são modelos iniciais; recomenda-se revisão jurídica antes da publicação oficial.
