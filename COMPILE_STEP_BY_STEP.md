# Guia Completo: Compilar APK Passo a Passo

## 🎯 Objetivo
Compilar o APK do OviTrap Simple e instalar no seu celular Android.

---

## 📋 Pré-requisitos

Verifique se você tem:
- [ ] Android Studio instalado
- [ ] JDK 11+ instalado
- [ ] Celular Android conectado via USB (ou emulador)
- [ ] Pelo menos 2GB de espaço em disco

---

## 🚀 PASSO 1: Preparar o Computador

### Windows
1. Baixe Android Studio: https://developer.android.com/studio
2. Instale normalmente
3. Abra Android Studio
4. Aguarde a instalação de componentes

### Mac/Linux
```bash
# Instale Android Studio
# https://developer.android.com/studio

# Ou via Homebrew (Mac)
brew install android-studio
```

---

## 📂 PASSO 2: Abrir o Projeto

### Via Android Studio
1. Abra Android Studio
2. Clique em "Open an Existing Project"
3. Navegue até a pasta `OviTrapSimple`
4. Selecione a pasta e clique "Open"
5. **Aguarde o Gradle sincronizar** (pode levar 5-10 minutos na primeira vez)

### Via Linha de Comando
```bash
cd OviTrapSimple
code .  # Se usar VS Code
# ou
open .  # Se usar Mac
# ou
explorer .  # Se usar Windows
```

---

## 📱 PASSO 3: Conectar Celular

### Habilitar Modo de Desenvolvedor
1. Abra "Configurações" no celular
2. Vá até "Sobre o telefone"
3. Procure "Número da compilação"
4. **Toque 7 vezes** em "Número da compilação"
5. Uma mensagem aparecerá: "Modo de desenvolvedor ativado"

### Habilitar Depuração USB
1. Volte para "Configurações"
2. Procure "Opções de desenvolvedor" (agora visível)
3. Abra "Opções de desenvolvedor"
4. Procure "Depuração USB"
5. **Habilite "Depuração USB"**
6. Conecte o celular via USB
7. Uma caixa de diálogo aparecerá pedindo permissão
8. Toque "Permitir" ou "Confiar neste computador"

### Verificar Conexão
```bash
adb devices
# Deve aparecer algo como:
# List of attached devices
# emulator-5554          device
# ou seu celular
```

---

## 🔨 PASSO 4: Compilar APK

### Opção A: Android Studio (Mais Fácil)

**Debug (para testes):**
1. Em Android Studio, clique no botão **Run** (ícone play verde)
2. Selecione seu celular na lista
3. Clique "OK"
4. Aguarde a compilação (~2-5 minutos)
5. O app será instalado automaticamente no celular

**Release (para distribuição):**
1. Clique em **Build** (no menu superior)
2. Clique em **Build Bundle(s) / APK(s)**
3. Clique em **Build APK(s)**
4. Aguarde a compilação
5. Uma notificação aparecerá: "Build Successful"
6. Clique em "Locate" para abrir a pasta com o APK

### Opção B: Linha de Comando

**Debug:**
```bash
cd OviTrapSimple
./gradlew assembleDebug

# Resultado em:
# app/build/outputs/apk/debug/app-debug.apk
```

**Release:**
```bash
cd OviTrapSimple
./gradlew assembleRelease

# Resultado em:
# app/build/outputs/apk/release/app-release.apk
```

**Windows (use .bat):**
```cmd
cd OviTrapSimple
gradlew.bat assembleDebug
```

---

## 📦 PASSO 5: Instalar APK

### Opção A: Android Studio (Automático)
- Se você usou "Run", o app já está instalado!
- Procure "OviTrap Simple" na tela inicial do celular

### Opção B: Linha de Comando
```bash
# Instalar APK debug
adb install app/build/outputs/apk/debug/app-debug.apk

# Ou forçar reinstalação
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### Opção C: Manualmente
1. Copie o arquivo `.apk` para o celular:
   ```bash
   adb push app/build/outputs/apk/debug/app-debug.apk /sdcard/Download/
   ```
2. No celular, abra o Gerenciador de Arquivos
3. Vá para Download
4. Toque no arquivo `.apk`
5. Clique "Instalar"
6. Se pedir "Fontes desconhecidas", habilite em Configurações

---

## ✅ PASSO 6: Testar o App

1. Abra "OviTrap Simple" no celular
2. Clique em "Selecionar Imagem"
3. Escolha uma foto da galeria
4. Ajuste o Threshold com o slider
5. Clique "Processar"
6. Veja o resultado!

---

## 📊 Tempos Esperados

| Etapa | Tempo |
|-------|-------|
| Primeira sincronização Gradle | 5-10 min |
| Compilação (debug) | 2-3 min |
| Compilação (release) | 3-5 min |
| Instalação | 30 seg |
| Processamento de imagem | 200-500 ms |

---

## 🐛 Troubleshooting

### "Gradle sync failed"
```bash
./gradlew clean
./gradlew build
```

### "Device not found"
```bash
adb kill-server
adb start-server
adb devices
```

### "Permission denied"
- Habilite "Fontes desconhecidas" em Configurações
- Ou use: `adb install -r app-debug.apk`

### "JAVA_HOME not set"
```bash
# Linux/Mac
export JAVA_HOME=/path/to/jdk

# Windows (PowerShell)
$env:JAVA_HOME = "C:\Program Files\Java\jdk-11"
```

### "SDK not found"
```bash
# Configure ANDROID_HOME
export ANDROID_HOME=/path/to/Android/Sdk
```

### Compilação muito lenta
- Aumente a RAM do Gradle em `gradle.properties`:
  ```
  org.gradle.jvmargs=-Xmx2048m
  ```
- Use SSD em vez de HD
- Feche outros programas

---

## 🎓 Entendendo o Processo

```
Código Java (.java)
    ↓
Compilado para Bytecode (.class)
    ↓
Convertido para DEX (Dalvik Executable)
    ↓
Empacotado em APK (arquivo ZIP)
    ↓
Assinado (debug ou release)
    ↓
Instalado no celular
    ↓
Executado no Android Runtime (ART)
```

---

## 📝 Checklist Final

- [ ] Android Studio instalado
- [ ] Projeto aberto
- [ ] Gradle sincronizado
- [ ] Celular conectado
- [ ] Depuração USB habilitada
- [ ] APK compilado
- [ ] APK instalado
- [ ] App testado
- [ ] Resultado correto

---

## 🎉 Pronto!

Você agora tem o OviTrap Simple funcionando no seu celular!

**Próximos passos:**
1. Teste com diferentes imagens
2. Ajuste o Threshold conforme necessário
3. Compartilhe com outros usuários
4. Reporte bugs ou sugestões

---

**Desenvolvido com ❤️ para combater a dengue** 🦟
