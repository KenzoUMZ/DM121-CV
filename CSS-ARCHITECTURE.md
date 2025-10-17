# Arquitetura CSS - Guia de Componentização

## 📐 Arquitetura do Projeto

Este projeto segue uma arquitetura CSS modular e escalável, inspirada em metodologias como BEM e Atomic Design.

## 🏗️ Estrutura de Camadas

### 1. **Reset Layer** (`reset.css`)
- Reset básico de estilos
- Box-sizing universal
- Estilos base do body
- Scrollbar customizada
- Seleção de texto

### 2. **Variables Layer** (`variables.css`)
- Variáveis CSS customizadas (CSS Custom Properties)
- Paleta de cores
- Sistema de espaçamento
- Border radius padronizado
- Sombras e efeitos
- Durações de transição
- Dimensões de layout

### 3. **Layout Layer** (`layout.css`)
- Estrutura principal do site
- Grid system principal
- Estilos de seção
- Títulos e subtítulos globais

### 4. **Components Layer** (`components/`)
- Componentes isolados e reutilizáveis
- Cada componente em seu próprio arquivo
- Estilos encapsulados por seção

### 5. **Responsive Layer** (`responsive.css`)
- Media queries centralizadas
- Breakpoints padronizados
- Ajustes de layout responsivo

## 📦 Componentes Detalhados

### **sidebar.css**
Responsabilidade: Barra lateral fixa com informações do perfil

**Elementos:**
- `.sidebar` - Container principal
- `.profile-section` - Seção de perfil
- `.profile-image` - Avatar circular
- `.progress-bar` - Barras de skill
- `.download-cv` - Botão de ação

### **hero.css**
Responsabilidade: Seção hero/banner principal

**Elementos:**
- `.hero` - Container com gradient
- `.hero-content` - Layout flex
- `.hero-text` - Conteúdo textual
- `.hire-btn` - Call-to-action button
- `.social-links` - Ícones sociais

### **services.css**
Responsabilidade: Grid de serviços oferecidos

**Elementos:**
- `.services-grid` - Grid layout 3 colunas
- `.service-card` - Card individual
- `.service-icon` - Ícones de serviço

### **pricing.css**
Responsabilidade: Planos e preços

**Elementos:**
- `.plans-grid` - Grid de planos
- `.plan-card` - Card de plano individual
- `.plan-card.featured` - Plano em destaque
- `.badge` - Badge de "Most Popular"
- `.plan-btn` / `.plan-btn-outline` - Botões de ação

### **recommendations.css**
Responsabilidade: Depoimentos e recomendações

**Elementos:**
- `.recommendations-grid` - Grid de cards
- `.recommendation-card` - Card de depoimento
- `.recommender` - Informações do autor
- `.stars` - Rating com estrelas

### **timeline.css**
Responsabilidade: Linha do tempo (educação e experiência)

**Elementos:**
- `.timeline` - Container da timeline
- `.timeline-item` - Item individual
- `.timeline-date` - Data/período
- `.timeline-content` - Conteúdo descritivo
- `.badge-yellow` - Badge de status

### **portfolio.css**
Responsabilidade: Galeria de projetos

**Elementos:**
- `.portfolio-filters` - Filtros de categoria
- `.portfolio-grid` - Grid de projetos
- `.portfolio-item` - Item individual
- `.portfolio-item.large` - Item maior (span 2)

### **blog.css**
Responsabilidade: Posts e artigos do blog

**Elementos:**
- `.blog-grid` - Grid de artigos
- `.blog-card` - Card de artigo
- `.blog-image` - Imagem destacada
- `.learn-more` - Link de leitura

### **contact.css**
Responsabilidade: Formulário e informações de contato

**Elementos:**
- `.contact-container` - Grid 2 colunas
- `.contact-form` - Formulário
- `.contact-info` - Informações
- `.info-item` - Item de informação
- `.icon-circle` - Ícone circular

### **footer.css**
Responsabilidade: Rodapé e logos de parceiros

**Elementos:**
- `.partners-grid` - Grid de logos
- `.partner-logo` - Logo individual
- `.footer` - Texto de copyright

## 🎨 Sistema de Variáveis

### Cores
```css
--primary-color: #FFC107;
--primary-hover: #FFB300;
--text-dark: #222;
--text-medium: #666;
--text-light: #888;
```

### Espaçamento
```css
--spacing-xs: 5px;
--spacing-sm: 10px;
--spacing-md: 20px;
--spacing-lg: 30px;
--spacing-xl: 40px;
--spacing-2xl: 60px;
```

### Border Radius
```css
--radius-sm: 4px;
--radius-md: 15px;
--radius-lg: 20px;
--radius-round: 25px;
--radius-circle: 50%;
```

### Sombras
```css
--shadow-sm: 0 2px 10px rgba(0, 0, 0, 0.05);
--shadow-md: 0 10px 30px rgba(0, 0, 0, 0.1);
--shadow-lg: 0 10px 30px rgba(0, 0, 0, 0.15);
--shadow-primary: 0 4px 12px rgba(255, 193, 7, 0.3);
```

## 📱 Breakpoints Responsivos

```css
@media (max-width: 1400px) { /* Desktop médio */ }
@media (max-width: 1200px) { /* Desktop pequeno */ }
@media (max-width: 968px)  { /* Tablet */ }
@media (max-width: 768px)  { /* Mobile */ }
```

## 🔧 Como Adicionar Novo Componente

1. **Criar arquivo do componente:**
   ```bash
   touch css/components/novo-componente.css
   ```

2. **Importar em main.css:**
   ```css
   @import url('css/components/novo-componente.css');
   ```

3. **Usar variáveis CSS:**
   ```css
   .novo-componente {
       padding: var(--spacing-lg);
       color: var(--text-dark);
       border-radius: var(--radius-md);
   }
   ```

4. **Adicionar responsividade:**
   Edite `css/responsive.css` e adicione media queries específicas

## ✅ Boas Práticas

### ✓ Use Variáveis CSS
```css
/* ✓ BOM */
padding: var(--spacing-lg);
color: var(--primary-color);

/* ✗ EVITE */
padding: 30px;
color: #FFC107;
```

### ✓ Componentes Independentes
Cada componente deve funcionar independentemente sem depender de estilos externos (exceto variáveis).

### ✓ Naming Convention
Use nomes descritivos e consistentes:
- `.component-name` - Componente principal
- `.component-name-item` - Sub-elemento
- `.component-name.modifier` - Modificador

### ✓ Mobile First (Opcional)
Considere começar com estilos mobile e usar `min-width` em vez de `max-width`.

### ✓ Performance
- Evite seletores muito profundos
- Use classes específicas
- Minimize !important

## 🎯 Hierarquia de Especificidade

1. Variáveis globais (`:root`)
2. Reset e base styles
3. Layout global
4. Componentes
5. Modificadores
6. Media queries

## 📚 Recursos Adicionais

- **BEM Methodology**: http://getbem.com/
- **CSS Variables**: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
- **Atomic Design**: https://bradfrost.com/blog/post/atomic-web-design/

---

**Vantagens desta Arquitetura:**

✅ Fácil manutenção
✅ Código reutilizável
✅ Escalável
✅ Organizado
✅ Fácil debug
✅ Colaboração facilitada
✅ Performance otimizada
