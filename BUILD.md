# Como Compilar o APK — OviTrap Simple

## 🎯 Opção 1: Android Studio (Recomendado - Mais Fácil)

### Passo 1: Instalar Android Studio
- Baixe em: https://developer.android.com/studio
- Instale no seu computador

### Passo 2: Abrir o Projeto
1. Abra Android Studio
2. Clique em "Open an Existing Project"
3. Selecione a pasta `OviTrapSimple`
4. Aguarde o Gradle sincronizar (pode levar 1-2 minutos)

### Passo 3: Conectar Celular
1. Conecte seu celular via USB
2. Habilite "Depuração USB":
   - Configurações → Sobre o telefone
   - Toque 7x em "Número da compilação"
   - Volte e abra "Opções de desenvolvedor"
   - Habilite "Depuração USB"

### Passo 4: Compilar e Instalar
**Opção A - Debug (para testes):**
1. Clique no botão Run (ícone play verde)
2. Selecione seu celular
3. Aguarde a compilação (~1-2 minutos)
4. O app será instalado automaticamente

**Opção B - Release (para distribuição):**
1. Build → Build Bundle(s) / APK(s) → Build APK(s)
2. Aguarde a compilação
3. Clique "Locate" para abrir a pasta com o APK
4. O arquivo estará em `app/build/outputs/apk/release/app-release.apk`

---

## 🎯 Opção 2: Linha de Comando (Para Desenvolvedores)

### Pré-requisitos
```bash
# Instale Java Development Kit (JDK) 11+
java -version

# Instale Android SDK
# Defina a variável de ambiente
export ANDROID_HOME=/path/to/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
```

### Compilar APK Debug
```bash
cd OviTrapSimple
./gradlew assembleDebug

# Resultado: app/build/outputs/apk/debug/app-debug.apk
```

### Compilar APK Release
```bash
cd OviTrapSimple
./gradlew assembleRelease

# Resultado: app/build/outputs/apk/release/app-release.apk
```

### Instalar no Celular
```bash
# Verifique se o celular está conectado
adb devices

# Instale o APK
adb install app/build/outputs/apk/debug/app-debug.apk

# Ou instale e abra
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.ovitrap.simple/.MainActivity
```

---

## 🎯 Opção 3: Instalar APK Manualmente

Se você já tiver um arquivo `.apk`:

1. **Transfira para o celular:**
   ```bash
   adb push app-debug.apk /sdcard/Download/
   ```

2. **Ou via email/WhatsApp:**
   - Envie o arquivo `.apk` para o celular
   - Abra no Gerenciador de Arquivos

3. **Instale no celular:**
   - Abra o Gerenciador de Arquivos
   - Localize o arquivo `.apk`
   - Toque para instalar
   - Se pedir "Fontes desconhecidas", habilite em Configurações

---

## 📊 Tamanho do APK

| Tipo | Tamanho | Descrição |
|------|---------|-----------|
| Debug | ~5MB | Para desenvolvimento/testes |
| Release | ~3MB | Otimizado, pronto para distribuição |

---

## ✅ Verificar Instalação

Após instalar, verifique:

```bash
# Listar apps instalados
adb shell pm list packages | grep ovitrap

# Abrir o app
adb shell am start -n com.ovitrap.simple/.MainActivity

# Ver logs
adb logcat | grep OviTrap
```

---

## 🐛 Troubleshooting

### Erro: "Gradle not found"
```bash
# Certifique-se de estar na pasta correta
cd OviTrapSimple

# Use o wrapper do Gradle
./gradlew --version
```

### Erro: "SDK not found"
```bash
# Configure a variável de ambiente
export ANDROID_HOME=/path/to/Android/Sdk
echo $ANDROID_HOME
```

### Erro: "Device not found"
```bash
# Reinicie o daemon ADB
adb kill-server
adb start-server
adb devices
```

### Erro: "Permission denied"
```bash
# Habilite "Fontes desconhecidas" em Configurações
# Ou use -r para forçar reinstalação
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### Compilação muito lenta
- Primeira compilação é lenta (Gradle download)
- Próximas serão mais rápidas
- Aumente a RAM do Gradle em `gradle.properties`:
  ```
  org.gradle.jvmargs=-Xmx2048m
  ```

---

## 📦 Estrutura do APK

Após compilar, o APK contém:

```
app-debug.apk
├── AndroidManifest.xml
├── classes.dex (código compilado)
├── resources.arsc (recursos)
└── lib/ (bibliotecas nativas, se houver)
```

---

## 🚀 Próximos Passos

1. ✅ Compile o APK
2. ✅ Instale no celular
3. ✅ Teste com uma imagem
4. ✅ Ajuste o Threshold se necessário
5. ✅ Compartilhe com outros!

---

## 📝 Notas Importantes

- **Primeira compilação:** Pode levar 5-10 minutos (Gradle download)
- **Próximas compilações:** 1-2 minutos
- **Emulador:** Você pode testar no emulador do Android Studio
- **Celulares simples:** Funciona em Android 5.0+ (qualquer celular)

---

**Pronto para compilar!** 🚀
