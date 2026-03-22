# 📚 Índice de Documentação — OviTrap Simple

## 🎯 Comece Aqui

1. **[README.md](README.md)** — Visão geral do projeto
2. **[QUICKSTART.md](QUICKSTART.md)** — Início rápido em 5 minutos
3. **[DOWNLOAD.md](DOWNLOAD.md)** — Como baixar e extrair

---

## 📖 Guias Detalhados

| Documento | Descrição | Para Quem |
|-----------|-----------|-----------|
| [COMPILE_STEP_BY_STEP.md](COMPILE_STEP_BY_STEP.md) | Compilação passo a passo | Iniciantes |
| [BUILD.md](BUILD.md) | Opções de build e troubleshooting | Desenvolvedores |
| [INSTALL.md](INSTALL.md) | Instruções de instalação | Todos |

---

## 💻 Código Fonte

### Java
- **[MainActivity.java](app/src/main/java/com/ovitrap/simple/MainActivity.java)** — Interface e seleção de imagem
- **[ImageProcessor.java](app/src/main/java/com/ovitrap/simple/ImageProcessor.java)** — Algoritmo de processamento

### XML
- **[activity_main.xml](app/src/main/res/layout/activity_main.xml)** — Layout da interface
- **[strings.xml](app/src/main/res/values/strings.xml)** — Textos e strings
- **[AndroidManifest.xml](app/src/main/AndroidManifest.xml)** — Configuração do app

### Gradle
- **[build.gradle.kts](build.gradle.kts)** — Configuração do projeto
- **[app/build.gradle.kts](app/build.gradle.kts)** — Configuração do app
- **[settings.gradle.kts](settings.gradle.kts)** — Configuração de módulos
- **[gradle.properties](gradle.properties)** — Propriedades do Gradle

---

## 🚀 Fluxo Recomendado

### Para Usuários Finais
1. Leia [README.md](README.md)
2. Siga [QUICKSTART.md](QUICKSTART.md)
3. Instale o APK

### Para Desenvolvedores
1. Leia [README.md](README.md)
2. Estude [COMPILE_STEP_BY_STEP.md](COMPILE_STEP_BY_STEP.md)
3. Analise o código em `app/src/main/java/`
4. Customize conforme necessário
5. Compile com [BUILD.md](BUILD.md)

### Para Contribuidores
1. Leia toda a documentação
2. Estude o código
3. Faça suas modificações
4. Teste localmente
5. Envie um pull request

---

## 📊 Estrutura do Projeto

```
OviTrapSimple/
├── 📄 Documentação
│   ├── README.md                    ← Leia primeiro!
│   ├── QUICKSTART.md                ← Início rápido
│   ├── COMPILE_STEP_BY_STEP.md     ← Compilação
│   ├── BUILD.md                     ← Build options
│   ├── INSTALL.md                   ← Instalação
│   ├── DOWNLOAD.md                  ← Download
│   └── INDEX.md                     ← Este arquivo
│
├── 🔧 Configuração
│   ├── build.gradle.kts
│   ├── settings.gradle.kts
│   ├── gradle.properties
│   ├── gradlew
│   ├── gradlew.bat
│   └── gradle/wrapper/
│
├── 📱 App
│   └── app/
│       ├── src/main/
│       │   ├── java/com/ovitrap/simple/
│       │   │   ├── MainActivity.java
│       │   │   └── ImageProcessor.java
│       │   ├── res/
│       │   │   ├── layout/activity_main.xml
│       │   │   └── values/strings.xml
│       │   └── AndroidManifest.xml
│       ├── build.gradle.kts
│       └── proguard-rules.pro
│
└── 📋 Outros
    └── .gitignore
```

---

## 🎓 Conceitos Principais

### Arquitetura
- **MainActivity** — Controla a UI e fluxo do app
- **ImageProcessor** — Processa imagens (escala de cinza, threshold, BFS)

### Algoritmo
1. Converter para escala de cinza
2. Aplicar threshold (binarização)
3. Detectar componentes conectados (BFS)
4. Contar objetos

### Tecnologias
- **Linguagem:** Java puro
- **Framework:** Android SDK nativo
- **Build:** Gradle 8.1
- **Compatibilidade:** Android 5.0+

---

## 🔍 Busca Rápida

### Quero...

| Objetivo | Documento |
|----------|-----------|
| Entender o projeto | [README.md](README.md) |
| Começar rapidamente | [QUICKSTART.md](QUICKSTART.md) |
| Compilar o APK | [COMPILE_STEP_BY_STEP.md](COMPILE_STEP_BY_STEP.md) |
| Instalar no celular | [INSTALL.md](INSTALL.md) |
| Resolver problemas | [BUILD.md](BUILD.md) |
| Entender o código | [MainActivity.java](app/src/main/java/com/ovitrap/simple/MainActivity.java) |
| Modificar o algoritmo | [ImageProcessor.java](app/src/main/java/com/ovitrap/simple/ImageProcessor.java) |
| Customizar a UI | [activity_main.xml](app/src/main/res/layout/activity_main.xml) |

---

## 📞 Suporte

### Problemas Comuns
- Veja [BUILD.md](BUILD.md) seção "Troubleshooting"
- Veja [COMPILE_STEP_BY_STEP.md](COMPILE_STEP_BY_STEP.md) seção "Troubleshooting"

### Dúvidas
- Leia [README.md](README.md)
- Consulte [QUICKSTART.md](QUICKSTART.md)
- Verifique [BUILD.md](BUILD.md)

---

## 📝 Licença

MIT — Livre para usar, modificar e distribuir

---

## 🎉 Pronto!

Escolha um documento acima e comece!

**Recomendação:** Comece com [README.md](README.md) → [QUICKSTART.md](QUICKSTART.md) → [COMPILE_STEP_BY_STEP.md](COMPILE_STEP_BY_STEP.md)

---

**Desenvolvido com ❤️ para combater a dengue** 🦟
