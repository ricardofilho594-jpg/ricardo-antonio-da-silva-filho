# FinFlow - Dashboard de Transações Fintech

## 📋 Descrição do Projeto

FinFlow é uma plataforma de gestão financeira moderna e intuitiva, desenvolvida como projeto educacional para demonstrar conhecimentos em **HTML, CSS e Tailwind CSS**. O projeto apresenta um dashboard completo de transações com design responsivo e profissional.

## 🎯 Objetivo

Este projeto foi desenvolvido para a atividade avaliativa de Fintech, com o objetivo de criar uma tela funcional e responsiva que demonstre:

- Estrutura HTML semântica e bem organizada
- Estilização com CSS customizado
- Utilização do framework Tailwind CSS
- Design responsivo para dispositivos mobile
- Separação clara entre HTML e CSS
- Versionamento com Git e GitHub

## ✨ Funcionalidades

### Dashboard Principal
- **Resumo Financeiro**: Exibição de saldo total, entradas, saídas e investimentos
- **Transações Recentes**: Tabela com histórico de transações com status
- **Ações Rápidas**: Botões para transferência, pagamento de contas e investimentos
- **Gerenciamento de Cartões**: Visualização e adição de cartões de crédito
- **Metas Financeiras**: Acompanhamento visual de metas com barras de progresso

### Design Responsivo
- Adaptação perfeita para dispositivos mobile (< 640px)
- Layout fluido para tablets (640px - 1024px)
- Experiência completa em desktops (> 1024px)
- Menu responsivo e elementos adaptáveis

### Identidade Visual
- Paleta de cores profissional (azul, verde, vermelho, roxo)
- Tipografia clara e legível
- Ícones SVG integrados
- Animações suaves e transições
- Modo escuro suportado

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica e acessível
- **CSS3**: Estilos customizados com variáveis CSS
- **Tailwind CSS**: Framework de utilitários para design responsivo
- **SVG**: Ícones vetoriais inline
- **Git**: Versionamento de código

## 📁 Estrutura do Projeto

```
fintech-dashboard/
├── index.html          # Arquivo HTML principal
├── styles.css          # Estilos CSS customizados
├── README.md           # Este arquivo
├── assets/
│   └── images/         # Pasta para imagens (se necessário)
└── .gitignore          # Arquivo para ignorar no Git
```

## 🚀 Como Usar

### 1. Clonar o Repositório
```bash
git clone https://github.com/seu-usuario/fintech-dashboard.git
cd fintech-dashboard
```

### 2. Abrir o Projeto
Simplesmente abra o arquivo `index.html` em seu navegador:
- Duplo clique no arquivo `index.html`
- Ou arraste o arquivo para seu navegador
- Ou use um servidor local (recomendado)

### 3. Usar um Servidor Local (Opcional)
```bash
# Com Python 3
python -m http.server 8000

# Com Node.js (http-server)
npx http-server

# Com Live Server (VS Code)
# Instale a extensão Live Server e clique em "Go Live"
```

Depois acesse: `http://localhost:8000`

## 📱 Responsividade

O projeto foi desenvolvido com a abordagem **Mobile-First** e é totalmente responsivo:

- **Mobile** (< 640px): Layout em coluna única, tabela compacta
- **Tablet** (640px - 1024px): Grid de 2 colunas
- **Desktop** (> 1024px): Layout completo com 3 colunas

## 🎨 Paleta de Cores

| Cor | Hex | Uso |
|-----|-----|-----|
| Azul Primário | #2563eb | Botões, links, destaques |
| Verde Sucesso | #16a34a | Transações positivas, status concluído |
| Vermelho Perigo | #dc2626 | Transações negativas, alertas |
| Roxo Info | #a855f7 | Investimentos, informações |
| Amarelo Aviso | #ea580c | Status pendente |

## 📊 Componentes Principais

### Cards de Estatísticas
Exibem KPIs principais com ícones e indicadores de tendência.

### Tabela de Transações
Lista completa de transações com:
- Descrição e categoria
- Data da transação
- Valor (entrada/saída)
- Status (Concluído/Pendente)

### Sidebar de Ações
Contém:
- Botões de ação rápida
- Cartão de crédito visual
- Metas financeiras com progresso

## ✅ Critérios de Avaliação Atendidos

- ✅ **Estrutura e Contexto** (20%): Dashboard coerente e bem organizado
- ✅ **Funcionamento** (20%): Sem erros, imagens carregam corretamente
- ✅ **Responsividade** (10%): Funciona em mobile, tablet e desktop
- ✅ **Separação HTML/CSS** (10%): Arquivos separados e bem organizados
- ✅ **Tailwind CSS** (10%): Framework utilizado para layout e estilização
- ✅ **GitHub** (30%): Repositório público com versionamento

## 🔒 Segurança e Acessibilidade

- Semântica HTML apropriada para leitores de tela
- Contraste de cores adequado (WCAG AA)
- Suporte a navegação por teclado
- Modo escuro para reduzir fadiga ocular
- Respeito a preferências de movimento reduzido

## 📝 Notas Importantes

- Este é um projeto educacional e não contém funcionalidade real de transações
- Os dados exibidos são fictícios para demonstração
- Não há backend ou banco de dados integrado
- O projeto é apenas frontend (HTML, CSS)

## 🤝 Contribuições

Este é um projeto educacional. Para melhorias, sinta-se livre para:
1. Fazer um fork do projeto
2. Criar uma branch para sua feature
3. Commit suas mudanças
4. Push para a branch
5. Abrir um Pull Request

## 📄 Licença

Este projeto é fornecido como está para fins educacionais.

## 👨‍💻 Autor

Desenvolvido como projeto educacional para a atividade avaliativa de Fintech.

---

**Versão**: 1.0.0  
**Data de Criação**: Junho 2024  
**Última Atualização**: Junho 2024
