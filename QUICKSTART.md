# Quick Start — OviTrap Simple

## 🚀 Começar em 5 minutos

### Passo 1: Preparar o Computador
```bash
# Instale Android Studio
# https://developer.android.com/studio

# Ou use a linha de comando (se tiver Android SDK)
export ANDROID_HOME=/path/to/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
```

### Passo 2: Abrir o Projeto
```bash
# Extraia o arquivo
tar -xzf OviTrapSimple.tar.gz
cd OviTrapSimple

# Abra no Android Studio
# File → Open → Selecione esta pasta
```

### Passo 3: Conectar Celular
1. Conecte via USB
2. Habilite "Depuração USB" em Configurações → Opções de Desenvolvedor
3. Autorize o computador no celular

### Passo 4: Compilar e Instalar
```bash
# Opção 1: Android Studio
# Clique no botão Run (play verde)

# Opção 2: Linha de Comando
./gradlew installDebug
```

### Passo 5: Usar o App
1. Abra "OviTrap Simple" no celular
2. Clique "Selecionar Imagem"
3. Escolha uma foto
4. Ajuste o Threshold (slider)
5. Clique "Processar"
6. Veja o resultado!

## 📊 Estrutura Mínima

```
OviTrapSimple/
├── app/src/main/java/com/ovitrap/simple/
│   ├── MainActivity.java         ← Interface (UI)
│   └── ImageProcessor.java       ← Processamento
├── app/src/main/res/
│   ├── layout/activity_main.xml  ← Layout
│   └── values/strings.xml        ← Textos
└── app/build.gradle.kts          ← Configuração
```

## 🎯 Código Principal

### MainActivity.java
- Seleciona imagem da galeria
- Exibe na tela
- Chama processamento

### ImageProcessor.java
- Converte para escala de cinza
- Aplica threshold
- Detecta componentes (BFS)
- Retorna contagem

## 🔧 Customizações Simples

### Mudar Threshold Padrão
Em `MainActivity.java`, linha ~45:
```java
seekBar.setProgress(150); // Mude de 127 para 150
```

### Mudar Tamanho Máximo da Imagem
Em `ImageProcessor.java`, linha ~20:
```java
if (bitmap.getWidth() > 1200) { // Mude de 800 para 1200
```

### Mudar Cores
Em `activity_main.xml`:
```xml
android:textColor="@android:color/holo_blue_dark" <!-- Mude a cor -->
```

## 🐛 Problemas Comuns

| Problema | Solução |
|----------|---------|
| "Device not found" | `adb kill-server && adb start-server` |
| "Permission denied" | Habilite "Fontes desconhecidas" |
| "Gradle sync failed" | `./gradlew clean && ./gradlew build` |
| Imagem muito grande | Reduz o tamanho em `ImageProcessor.java` |

## 📱 Testar sem Celular

Use o emulador do Android Studio:
1. Tools → Device Manager
2. Crie um novo emulador
3. Clique Run

## 📦 Gerar APK para Distribuição

```bash
# Debug (para testes)
./gradlew assembleDebug
# Resultado: app/build/outputs/apk/debug/app-debug.apk

# Release (para publicar)
./gradlew assembleRelease
# Resultado: app/build/outputs/apk/release/app-release.apk
```

## ✅ Checklist

- [ ] Android Studio instalado
- [ ] Celular conectado via USB
- [ ] Depuração USB habilitada
- [ ] Projeto aberto em Android Studio
- [ ] Gradle sincronizado
- [ ] App compilado e instalado
- [ ] App testado com uma imagem

---

**Pronto! Agora é só usar!** 🎉
