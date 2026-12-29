# Agenda da Manicure — projeto Android e iOS

Este pacote contém o HTML original dentro de `www/index.html` e a configuração inicial do Capacitor.

## O que já está preparado
- Nome: Agenda da Manicure
- Identificador: `br.com.agendadamanicure.app`
- Conteúdo web original copiado para `www/index.html`
- Configuração inicial do Capacitor para Android e iOS
- Arte-fonte SVG do ícone preto e dourado

## Requisitos para compilar
- Node.js LTS e npm
- Android: Android Studio, Android SDK e JDK compatível
- iPhone: macOS e Xcode. Para distribuição na App Store, conta Apple Developer e assinatura/certificados exigidos pela Apple.

## Comandos iniciais
Na pasta do projeto:

```bash
npm install
npx cap add android
npx cap add ios
npx cap sync
npx cap open android
npx cap open ios
```

O comando `npx cap add ios` deve ser executado em um Mac com ambiente Xcode configurado. Para gerar APK/AAB, abra o projeto Android no Android Studio e use Build > Generate Signed Bundle / APK.

## Atenções antes de vender
1. O HTML original usa `localStorage`; os dados ficam no armazenamento local do aplicativo/aparelho. Desinstalar, limpar os dados ou trocar de aparelho pode apagar os registros. Faça e teste cópias de segurança.
2. O link de agendamento público é montado a partir do endereço atual da página. No aplicativo nativo, esse endereço pode não ser um endereço público acessível às clientes. Antes da venda, hospede a versão web em HTTPS e teste o link público de agendamento em outro celular.
3. Os links do WhatsApp usam `target="_blank"`. Teste em aparelhos reais; poderá ser necessário configurar tratamento de links externos no Capacitor para abrir WhatsApp/navegador corretamente.
4. Este pacote é um projeto-fonte inicial, não é um APK/IPA compilado nem assinado.
5. O ícone SVG é a arte-fonte. Android e iOS exigem conjuntos de ícones em tamanhos e formatos próprios; gere-os e configure-os no Android Studio/Xcode antes da publicação.

## Licença individual
Inclua termos de licença na oferta e no manual. A licença contratual não impede tecnicamente a cópia do HTML. Para controle técnico de licenças, será necessário desenvolver autenticação/validação de acesso e uma arquitetura apropriada.


## Compilar Android usando apenas o celular (GitHub Actions)
1. Crie um repositório no GitHub e envie o conteúdo desta pasta para a raiz do repositório (incluindo `.github/workflows/android-apk.yml`).
2. Abra a aba Actions no repositório e habilite workflows, se o GitHub solicitar.
3. Execute `Build Android APK` com `Run workflow`, ou aguarde o fluxo iniciar após o envio para a branch `main`.
4. Quando terminar, abra a execução e baixe o artifact `agenda-da-manicure-debug-apk`.
5. Extraia o ZIP do artifact no celular e instale o APK. O Android poderá solicitar autorização para instalar apps dessa origem.

Este fluxo gera um APK de depuração para testes, não um APK de lançamento assinado para distribuição comercial. Para venda/publicação, será necessário configurar assinatura de release e fazer testes de segurança e funcionamento.
