# DM121-CV - Portfolio Website

Um projeto de currículo/portfólio web responsivo e modular, construído com HTML CSS e Javascript.

## 📁 Estrutura do Projeto

```
DM121-CV/
├── index.html              # Arquivo HTML principal
├── main.css                # Arquivo CSS principal (importa todos os componentes)
├── styles.css              # Arquivo CSS legado (backup)
├── assets/                 # Imagens e recursos
└── css/
    ├── reset.css           # Reset CSS e estilos base
    ├── variables.css       # Variáveis CSS (cores, espaçamentos, etc)
    ├── layout.css          # Layout principal e estrutura
    ├── responsive.css      # Media queries e responsividade
    └── components/
        ├── sidebar.css     # Barra lateral (perfil, skills, etc)
        ├── hero.css        # Seção hero (cabeçalho principal)
        ├── services.css    # Seção de serviços
        ├── pricing.css     # Seção de planos de preço
        ├── recommendations.css  # Seção de recomendações
        ├── timeline.css    # Timeline (educação e experiência)
        ├── portfolio.css   # Galeria de portfólio
        ├── blog.css        # Seção de blog
        ├── contact.css     # Formulário e informações de contato
        └── footer.css      # Rodapé e parceiros
```

## 🎨 Componentes

### 1. **Sidebar** (`sidebar.css`)
- Foto de perfil com rating
- Informações pessoais
- Barras de progresso de skills
- Lista de conhecimentos
- Botão de download CV

### 2. **Hero** (`hero.css`)
- Apresentação principal
- Foto profissional
- Botão call-to-action
- Links de redes sociais

### 3. **Services** (`services.css`)
- Grid de 6 cards de serviços
- Ícones e descrições
- Efeitos hover

### 4. **Pricing** (`pricing.css`)
- 3 planos de preço
- Plano em destaque
- Lista de features
- Botões de ação

### 5. **Recommendations** (`recommendations.css`)
- Cards de depoimentos
- Sistema de estrelas
- Foto e informações do recomendador

### 6. **Timeline** (`timeline.css`)
- Educação
- Histórico de trabalho
- Layout de linha do tempo

### 7. **Portfolio** (`portfolio.css`)
- Filtros de categoria
- Grid de projetos
- Lightbox effect hover

### 8. **Blog** (`blog.css`)
- Cards de artigos
- Imagens de destaque
- Links "Learn More"

### 9. **Contact** (`contact.css`)
- Formulário de contato
- Informações de contato
- Ícones e layout em grid

### 10. **Footer** (`footer.css`)
- Logos de parceiros
- Copyright

## 🎯 Variáveis CSS

O arquivo `variables.css` contém todas as variáveis de design:

- **Cores**: Primárias, texto, backgrounds
- **Espaçamentos**: Sistema de spacing consistente
- **Border Radius**: Diferentes tamanhos de bordas arredondadas
- **Sombras**: Conjunto de sombras padronizadas
- **Transições**: Durações de animação
- **Layout**: Dimensões principais

## 📱 Responsividade

O arquivo `responsive.css` contém media queries para:

- **Desktop Grande** (>1400px)
- **Desktop** (1200px - 1400px)
- **Tablet** (768px - 1200px)
- **Mobile** (<768px)

## 🎨 Paleta de Cores

- **Primária**: `#FFC107` (Amarelo)
- **Primária Hover**: `#FFB300`
- **Texto Escuro**: `#222222`
- **Texto Médio**: `#666666`
- **Texto Claro**: `#888888`
- **Background Branco**: `#FFFFFF`
- **Background Claro**: `#FAFAFA`

## 🚀 Como Usar

1. Clone ou baixe o projeto
2. Abra `index.html` no navegador
3. Para modificar estilos, edite os arquivos CSS em `css/components/`
4. Para mudar cores/espaçamentos globais, edite `css/variables.css`

## 🔧 Customização

### Alterando Cores
Edite as variáveis em `css/variables.css`:
```css
:root {
    --primary-color: #FFC107;
    --primary-hover: #FFB300;
}
```

### Modificando Layout
Ajuste `css/layout.css` para mudar a estrutura geral.

### Adicionando Novos Componentes
1. Crie um novo arquivo em `css/components/`
2. Importe-o em `main.css`

## 📦 Arquivos

- **main.css**: Ponto de entrada, importa todos os componentes
- **styles.css**: Backup do CSS original monolítico

## ✨ Features

- ✅ 100% HTML e CSS puro
- ✅ Componentização modular
- ✅ Sistema de variáveis CSS
- ✅ Totalmente responsivo
- ✅ Animações suaves
- ✅ Efeitos hover interativos
- ✅ Fácil manutenção
- ✅ Código organizado e escalável

## 📝 Notas

- Todos os componentes são independentes
- Fácil adicionar/remover seções
- Código limpo e bem comentado
- Otimizado para performance

---

**Desenvolvido com ❤️ usando HTML e CSS**
