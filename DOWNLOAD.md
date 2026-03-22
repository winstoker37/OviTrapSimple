# 📥 Download e Instalação — OviTrap Simple

## 🎯 Opção 1: Baixar Projeto Completo (Recomendado)

O projeto está disponível como arquivo compactado:

**Arquivo:** `OviTrapSimple.tar.gz` (13 KB)

### No Linux/Mac
```bash
# Extrair
tar -xzf OviTrapSimple.tar.gz

# Entrar na pasta
cd OviTrapSimple

# Abrir no Android Studio
open .
```

### No Windows
1. Baixe um programa de descompactação (7-Zip, WinRAR, etc.)
2. Clique direito em `OviTrapSimple.tar.gz`
3. Selecione "Extrair aqui"
4. Abra a pasta `OviTrapSimple`
5. Clique direito → "Abrir com" → Android Studio

---

## 🎯 Opção 2: Clonar do GitHub (Quando Disponível)

```bash
git clone https://github.com/seu-usuario/OviTrapSimple.git
cd OviTrapSimple
```

---

## 🎯 Opção 3: Criar do Zero

Se preferir criar manualmente:

1. Abra Android Studio
2. File → New → New Project
3. Selecione "Empty Activity"
4. Configure:
   - Name: OviTrap Simple
   - Package: com.ovitrap.simple
   - Minimum SDK: API 21
5. Copie os arquivos Java e XML deste projeto

---

## 📂 Estrutura do Projeto

Após extrair, você terá:

```
OviTrapSimple/
├── README.md                          ← Leia primeiro!
├── QUICKSTART.md                      ← Início rápido
├── COMPILE_STEP_BY_STEP.md           ← Compilação passo a passo
├── BUILD.md                           ← Opções de build
├── INSTALL.md                         ← Instalação
├── DOWNLOAD.md                        ← Este arquivo
│
├── app/
│   ├── src/main/
│   │   ├── java/com/ovitrap/simple/
│   │   │   ├── MainActivity.java      ← Interface
│   │   │   └── ImageProcessor.java    ← Processamento
│   │   ├── res/
│   │   │   ├── layout/activity_main.xml
│   │   │   └── values/strings.xml
│   │   └── AndroidManifest.xml
│   ├── build.gradle.kts
│   └── proguard-rules.pro
│
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew                            ← Script Linux/Mac
├── gradlew.bat                        ← Script Windows
└── gradle/wrapper/                    ← Gradle wrapper
```

---

## ✅ Verificar Download

Após extrair, verifique se tem:

```bash
cd OviTrapSimple

# Verificar estrutura
ls -la
ls -la app/src/main/java/com/ovitrap/simple/

# Deve mostrar:
# MainActivity.java
# ImageProcessor.java
```

---

## 🚀 Próximo Passo

Após extrair o projeto:

1. Abra em Android Studio
2. Siga o guia em `COMPILE_STEP_BY_STEP.md`
3. Compile o APK
4. Instale no celular

---

## 📊 Tamanho dos Arquivos

| Arquivo | Tamanho | Descrição |
|---------|---------|-----------|
| OviTrapSimple.tar.gz | 13 KB | Projeto compactado |
| Projeto extraído | ~200 KB | Código fonte |
| APK debug | ~5 MB | Após compilação |
| APK release | ~3 MB | Otimizado |

---

## 🔧 Requisitos Mínimos

- Android Studio 2023.1+
- JDK 11+
- 2GB RAM
- 500MB espaço em disco

---

## 🆘 Problemas ao Extrair

### "Arquivo corrompido"
- Baixe novamente
- Verifique o hash (se disponível)
- Use 7-Zip em vez de WinRAR

### "Permissão negada"
```bash
chmod -R 755 OviTrapSimple/
```

### "Caminho muito longo" (Windows)
- Mude para uma pasta mais próxima da raiz
- Exemplo: `C:\Projects\OviTrapSimple`

---

## 📝 Checklist

- [ ] Arquivo baixado
- [ ] Arquivo extraído
- [ ] Estrutura verificada
- [ ] Android Studio aberto
- [ ] Projeto carregado
- [ ] Gradle sincronizado
- [ ] Pronto para compilar

---

## 🎉 Pronto!

Agora você tem o código completo. Siga o guia `COMPILE_STEP_BY_STEP.md` para compilar e instalar.

---

**Desenvolvido com ❤️ para combater a dengue** 🦟
