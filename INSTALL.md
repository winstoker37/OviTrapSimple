# Instruções de Instalação — OviTrap Simple

## Para Usuários (Instalar APK)

### Opção 1: Android Studio (Mais Fácil)

1. **Baixe Android Studio** → https://developer.android.com/studio
2. **Abra o projeto:**
   - File → Open → Selecione a pasta `OviTrapSimple`
3. **Conecte seu celular via USB**
4. **Habilite Modo de Desenvolvedor:**
   - Configurações → Sobre o telefone → Toque 7x em "Número da compilação"
   - Volte e abra "Opções de desenvolvedor"
   - Habilite "Depuração USB"
5. **Clique em Run (botão play verde)**

### Opção 2: Linha de Comando

```bash
cd OviTrapSimple

# Gerar APK
./gradlew assembleDebug

# Instalar
adb install app/build/outputs/apk/debug/app-debug.apk
```

### Opção 3: Instalar APK Manualmente

1. Copie o arquivo `.apk` para o celular
2. Abra o Gerenciador de Arquivos
3. Toque no `.apk`
4. Clique "Instalar"

## Requisitos

- **Celular:** Android 5.0+ (qualquer celular simples)
- **Computador:** Android Studio 2023.1+
- **Espaço:** ~50MB para compilar, 3MB para app

## Troubleshooting

### Erro: "SDK not found"
```bash
export ANDROID_HOME=/path/to/Android/Sdk
```

### Erro: "Device not found"
```bash
adb kill-server
adb start-server
adb devices
```

### Erro: "Permission denied"
Habilite "Fontes desconhecidas" em Configurações

---

**Pronto para usar!** 🚀
