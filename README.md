# EnduNAD+ Landing Page

Landing page moderna e futurista para o suplemento EnduNAD+ - Protocolo de Alta Performance para Executivos e Founders.

## 🚀 Tecnologias

- HTML5
- CSS3 (Design moderno e futurista)
- JavaScript Vanilla
- Responsive Design

## 📋 Estrutura

```
landing page/
├── index.html          # Página principal
├── styles.css          # Estilos CSS
├── script.js           # Interatividade JavaScript
├── vercel.json         # Configuração Vercel
├── .gitignore          # Arquivos ignorados pelo Git
├── README.md           # Este arquivo
└── images/             # Imagens do produto
    ├── product-1.jpg   # Frasco principal
    ├── product-2.jpg   # Frasco com embalagem
    ├── product-3.jpg   # Frasco, embalagem e folheto
    ├── product-4.jpg   # Frasco com cápsulas
    └── product-5.jpg   # Frasco, embalagem e cápsulas
```

## 🎨 Características

### Design
- **Paleta de cores futurista**: Gradientes em azul ciano (#00D9FF), roxo (#7B2FFF) e rosa (#FF2E97)
- **Tipografia moderna**: Inter e Space Grotesk
- **Animações suaves**: Floating badges, gradient orbs, fade-in effects
- **Efeitos parallax**: Orbs interativos que seguem o mouse
- **Design responsivo**: Otimizado para desktop, tablet e mobile

### Seções da Landing Page

1. **Hero Section**
   - Headline forte e subheadline persuasiva
   - CTAs principais
   - Estatísticas do produto
   - Imagem do produto com badges flutuantes

2. **Pain Points**
   - Identificação dos desafios de executivos
   - Cards interativos com problemas reais
   - Callout com mensagem de impacto

3. **Protocolo em 3 Pilares**
   - Sono & Gestão de Stress
   - Movimento & Energia
   - Suplementação Inteligente (EnduNAD+)

4. **Ciência do NAD+**
   - Explicação educacional sobre NAD+
   - Breakdown da fórmula do EnduNAD+
   - Visual atrativo do produto

5. **Benefícios**
   - 6 benefícios principais
   - Cards com ícones e descrições
   - Disclaimer sobre expectativas realistas

6. **Prova Social**
   - Depoimentos de executivos
   - Badge de validação científica
   - Casos de uso reais

7. **Showcase do Produto**
   - Galeria de imagens
   - Especificações detalhadas
   - Highlights dos ingredientes

8. **Oferta**
   - Pacotes de 3 e 6 frascos
   - Processo em 3 passos
   - Garantias de segurança

9. **FAQ**
   - Accordion interativo
   - Respostas honestas e transparentes
   - 7 perguntas principais

10. **CTA Final**
    - Chamada para ação forte
    - Link para compra

## 🔗 Links Importantes

**ATENÇÃO**: Você precisa substituir o link do NutriProfits no código!

Procure por `https://go.nutriprofits.com.br/SEULINK` em `index.html` e substitua por seu link real de afiliado.

Os links aparecem em:
- Botão "Começar Agora" no navbar
- Botão "Conhecer o Protocolo" no hero (âncora)
- Pacotes de 3 e 6 frascos (3 lugares)
- CTA final

## 📦 Como Adicionar as Imagens

1. Salve as 5 fotos do produto que você enviou
2. Renomeie-as para:
   - `product-1.jpg` (frasco sozinho)
   - `product-2.jpg` (frasco + caixa)
   - `product-3.jpg` (frasco + caixa + folheto)
   - `product-4.jpg` (frasco + cápsulas)
   - `product-5.jpg` (frasco + caixa + cápsulas)
3. Coloque todas na pasta `images/`

## 🚀 Deploy no Vercel via GitHub

### Passo 1: Criar Repositório no GitHub

1. Acesse [GitHub](https://github.com)
2. Clique em "New repository"
3. Nome sugerido: `endunad-landing-page`
4. Deixe como **Public** ou **Private** (sua escolha)
5. **NÃO** inicialize com README
6. Clique em "Create repository"

### Passo 2: Enviar Código para o GitHub

Abra o terminal na pasta do projeto e execute:

```bash
# Inicializar repositório Git
git init

# Adicionar todos os arquivos
git add .

# Fazer commit inicial
git commit -m "Initial commit: EnduNAD+ landing page"

# Adicionar repositório remoto (substitua USERNAME e REPO_NAME)
git remote add origin https://github.com/USERNAME/REPO_NAME.git

# Enviar para o GitHub
git branch -M main
git push -u origin main
```

**Nota**: Substitua `USERNAME` pelo seu usuário do GitHub e `REPO_NAME` pelo nome do repositório que você criou.

### Passo 3: Deploy no Vercel

1. Acesse [Vercel](https://vercel.com)
2. Faça login (pode usar sua conta GitHub)
3. Clique em "Add New..." → "Project"
4. Selecione o repositório `endunad-landing-page`
5. Clique em "Import"
6. **Configure o projeto**:
   - Framework Preset: **Other**
   - Root Directory: `./` (deixe padrão)
   - Build Command: (deixe vazio)
   - Output Directory: (deixe vazio)
7. Clique em "Deploy"

### Passo 4: Aguardar Deploy

O Vercel vai:
- Fazer build automático
- Gerar URL de produção (ex: `endunad-landing-page.vercel.app`)
- Configurar HTTPS automaticamente

Em 1-2 minutos sua landing page estará no ar!

### Passo 5: Customizar Domínio (Opcional)

Se você tiver um domínio próprio:

1. No painel do Vercel, vá em "Settings" → "Domains"
2. Adicione seu domínio
3. Configure DNS conforme instruções do Vercel

## 🔄 Atualizar a Landing Page

Sempre que fizer mudanças:

```bash
git add .
git commit -m "Descrição das mudanças"
git push
```

O Vercel vai fazer deploy automático das mudanças!

## ✅ Checklist Antes do Deploy

- [ ] Substituir `https://go.nutriprofits.com.br/SEULINK` pelo link real do NutriProfits
- [ ] Adicionar as 5 imagens do produto na pasta `images/`
- [ ] Testar a landing page localmente (abrir `index.html` no navegador)
- [ ] Verificar se todos os links funcionam
- [ ] Testar responsividade em mobile
- [ ] Fazer push para GitHub
- [ ] Fazer deploy no Vercel

## 📱 Responsividade

A landing page é totalmente responsiva e otimizada para:

- **Desktop** (1920px+)
- **Laptop** (1024px - 1920px)
- **Tablet** (768px - 1024px)
- **Mobile** (320px - 768px)

## ⚡ Performance

- Lazy loading de imagens
- CSS otimizado
- JavaScript com debounce
- Animações com GPU acceleration
- Fontes otimizadas do Google Fonts

## 🎯 Conversão

A landing page foi estruturada seguindo princípios de copywriting para alta conversão:

- **AIDA**: Atenção, Interesse, Desejo, Ação
- **PAS**: Problema, Agitação, Solução
- **Prova social**: Depoimentos e validação científica
- **Urgência sutil**: Ciclos de 4-12 semanas
- **Transparência**: Sem promessas falsas, expectativas realistas

## 📞 Suporte

Para dúvidas ou problemas com o deploy, consulte:

- [Documentação Vercel](https://vercel.com/docs)
- [Documentação GitHub](https://docs.github.com)

## 📝 Licença

© 2026 EnduNAD+. Todos os direitos reservados.

---

Desenvolvido com foco em alta performance e conversão para o protocolo EnduNAD+.