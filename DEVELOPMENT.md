# Guia de Desenvolvimento - Moda Gestão Mobile

## Configuração do Ambiente

### Pré-requisitos
- Node.js 18+
- React Native CLI
- Android Studio
- Java Development Kit (JDK) 11+
- Git

### Instalação

1. **Clone o repositório**
```bash
git clone https://github.com/modagestao/mobile-app.git
cd mobile-app
```

2. **Instale as dependências**
```bash
npm install
```

3. **Configure o Android Studio**
- Abra o Android Studio
- Configure o SDK do Android (API 34)
- Configure o emulador Android

4. **Execute o projeto**
```bash
# Android
npx react-native run-android

# iOS (futuro)
npx react-native run-ios
```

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
└── package.json
```

## Padrões de Desenvolvimento

### TypeScript
- Use TypeScript para todos os arquivos
- Defina tipos para props, state e funções
- Use interfaces para objetos complexos

### Componentes
- Use componentes funcionais com hooks
- Mantenha componentes pequenos e focados
- Use props tipadas

### Estado
- Use Redux Toolkit para estado global
- Use useState para estado local
- Use AsyncStorage para persistência

### Navegação
- Use React Navigation
- Defina tipos para parâmetros de navegação
- Use deep linking quando necessário

### Estilização
- Use StyleSheet.create()
- Mantenha estilos consistentes
- Use tema centralizado

## Comandos Úteis

### Desenvolvimento
```bash
# Iniciar Metro bundler
npm start

# Executar no Android
npm run android

# Executar no iOS
npm run ios

# Limpar cache
npm run clean
```

### Build
```bash
# Build Android APK
npm run build:android

# Build Android Bundle
npm run build:android-bundle
```

### Testes
```bash
# Executar testes
npm test

# Lint
npm run lint

# Lint com correção
npm run lint:fix
```

## Integração com Sistema Web

### Banco de Dados
- **URL:** https://ajkvaupimooibsvhqhto.supabase.co
- **Tabelas:** Mesmas do sistema web
- **Autenticação:** Supabase Auth compartilhada

### APIs
- Todas as funções do Supabase
- Edge Functions existentes
- Webhooks do WooCommerce

## Funcionalidades Mobile

### Recursos Específicos
- **Modo Offline:** Funcionalidade básica sem internet
- **Sincronização:** Sincronização em background
- **Notificações:** Push notifications
- **Scanner:** Código de barras
- **Assinatura:** Digital para comprovantes
- **Geolocalização:** Para vendas externas

## Debugging

### React Native Debugger
```bash
# Instalar React Native Debugger
npm install -g react-native-debugger

# Executar
react-native-debugger
```

### Flipper
- Instale o Flipper
- Conecte o dispositivo
- Use as ferramentas de debug

### Logs
```bash
# Android
npx react-native log-android

# iOS
npx react-native log-ios
```

## Deploy

### Android
1. **Gerar keystore**
```bash
keytool -genkey -v -keystore moda-gestao.keystore -alias moda-gestao -keyalg RSA -keysize 2048 -validity 10000
```

2. **Configurar gradle.properties**
```properties
MYAPP_UPLOAD_STORE_FILE=moda-gestao.keystore
MYAPP_UPLOAD_KEY_ALIAS=moda-gestao
MYAPP_UPLOAD_STORE_PASSWORD=***
MYAPP_UPLOAD_KEY_PASSWORD=***
```

3. **Build release**
```bash
cd android
./gradlew assembleRelease
```

### Google Play Store
1. Crie conta de desenvolvedor
2. Configure o projeto
3. Faça upload do AAB
4. Configure a loja

## Troubleshooting

### Problemas Comuns

**Metro bundler não inicia**
```bash
npx react-native start --reset-cache
```

**Erro de dependências**
```bash
rm -rf node_modules
npm install
```

**Erro de build Android**
```bash
cd android
./gradlew clean
cd ..
npx react-native run-android
```

**Erro de permissões**
```bash
chmod +x android/gradlew
```

## Contribuição

### Workflow
1. Fork do repositório
2. Criar branch para feature
3. Desenvolver com testes
4. Pull request com descrição

### Padrões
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
