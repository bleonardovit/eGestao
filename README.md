# Moda Gestão - Aplicativo Android

## Visão Geral
Aplicativo Android para o sistema de gestão comercial Moda Gestão, desenvolvido para funcionar em conjunto com o sistema web, utilizando o mesmo banco de dados Supabase.

## Tecnologia Escolhida: React Native
- **Linguagem:** TypeScript/JavaScript
- **Framework:** React Native
- **Banco de Dados:** Supabase (mesmo do sistema web)
- **Navegação:** React Navigation
- **UI:** React Native Elements / NativeBase
- **Estado:** Redux Toolkit / Zustand
- **Autenticação:** Supabase Auth

## Funcionalidades do App

### Módulos Principais
1. **Dashboard** - Métricas e KPIs em tempo real
2. **PDV Mobile** - Ponto de venda otimizado para mobile
3. **Gestão de Produtos** - Consulta e edição de produtos
4. **Controle de Estoque** - Movimentações e consultas
5. **Clientes** - Cadastro e consulta de clientes
6. **Relatórios** - Visualização de relatórios essenciais
7. **Sincronização** - Sincronização offline/online

### Recursos Específicos Mobile
- **Modo Offline** - Funcionalidade básica sem internet
- **Sincronização Automática** - Sincronização em background
- **Notificações Push** - Alertas de estoque baixo, vendas, etc.
- **Scanner de Código de Barras** - Para produtos
- **Assinatura Digital** - Para comprovantes
- **Geolocalização** - Para vendas externas

## Estrutura do Projeto

```
android-app/
├── src/
│   ├── components/          # Componentes reutilizáveis
│   ├── screens/            # Telas do aplicativo
│   ├── navigation/         # Configuração de navegação
│   ├── services/           # Serviços (API, Supabase)
│   ├── store/             # Gerenciamento de estado
│   ├── utils/             # Utilitários
│   ├── types/             # Tipos TypeScript
│   └── assets/            # Imagens, ícones, etc.
├── android/               # Código nativo Android
├── ios/                   # Código nativo iOS (futuro)
├── package.json
└── README.md
```

## Configuração do Ambiente

### Pré-requisitos
- Node.js 18+
- React Native CLI
- Android Studio
- Java Development Kit (JDK) 11+

### Instalação
```bash
cd android-app
npm install
npx react-native run-android
```

## Integração com Sistema Web

### Banco de Dados Compartilhado
- **URL:** https://ajkvaupimooibsvhqhto.supabase.co
- **Tabelas:** Mesmas do sistema web
- **Autenticação:** Supabase Auth compartilhada

### APIs Compartilhadas
- Todas as funções do Supabase
- Edge Functions existentes
- Webhooks do WooCommerce

## Desenvolvimento

### Estrutura de Pastas Detalhada
- `src/screens/` - Cada tela do app
- `src/components/` - Componentes reutilizáveis
- `src/services/` - Integração com Supabase
- `src/store/` - Redux/Zustand para estado global
- `src/utils/` - Funções auxiliares
- `src/types/` - Tipos TypeScript compartilhados

### Padrões de Desenvolvimento
- TypeScript para tipagem
- Componentes funcionais com hooks
- Arquitetura limpa e modular
- Testes unitários com Jest
- E2E com Detox

## Deploy e Distribuição

### Android
- **Google Play Store** - Versão pública
- **APK** - Instalação direta
- **AAB** - Android App Bundle

### Configurações
- **Package Name:** com.modagestao.app
- **Version Code:** 1.0.0
- **Target SDK:** 34 (Android 14)
- **Min SDK:** 21 (Android 5.0)

## Roadmap

### Fase 1 - MVP (4-6 semanas)
- [ ] Configuração do projeto
- [ ] Autenticação
- [ ] Dashboard básico
- [ ] PDV mobile
- [ ] Sincronização básica

### Fase 2 - Funcionalidades Avançadas (6-8 semanas)
- [ ] Gestão completa de produtos
- [ ] Controle de estoque
- [ ] Relatórios mobile
- [ ] Modo offline
- [ ] Notificações push

### Fase 3 - Otimizações (4-6 semanas)
- [ ] Scanner de código de barras
- [ ] Assinatura digital
- [ ] Geolocalização
- [ ] Performance e UX
- [ ] Testes e deploy

## Contribuição

### Como Contribuir
1. Fork do repositório
2. Criar branch para feature
3. Desenvolver com testes
4. Pull request com descrição

### Padrões de Código
- ESLint + Prettier
- Conventional Commits
- Code Review obrigatório
- Testes unitários

## Suporte

### Documentação
- [React Native Docs](https://reactnative.dev/)
- [Supabase Docs](https://supabase.com/docs)
- [Android Studio](https://developer.android.com/studio)

### Contato
- **Email:** dev@modagestao.com
- **Slack:** #android-dev
- **Issues:** GitHub Issues
