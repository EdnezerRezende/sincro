# Passo a passo: Firebase, Play Console e AdMob funcionando

Siga na ordem: cada etapa depende da anterior. Os nomes de menu das consoles mudam de vez em
quando; se um não bater, use a busca no topo da console.

## Situação verificada em 30/11/2026

| Item | Situação |
|---|---|
| Impressão digital no Firebase | Debug e **upload** registradas (etapa 1 feita; commit pendente). Falta a da Play (etapa 4). |
| Segredos no GitHub (environment `android-release`) | Nenhum. O workflow "Android release" termina em segundos sem gerar nada. |
| `privacidade.html`, `excluir-conta.html`, `app-ads.txt` | No ar (HTTP 200) |
| IDs do AdMob no app | Configurados |
| Estado das consoles | Não verificado (precisa do seu login) |

## 1. Firebase: registrar a chave de upload

1. [console.firebase.google.com](https://console.firebase.google.com) → projeto **sincro-3ac01** →
   engrenagem → **Configurações do projeto** → **Seus apps** → app Android
   `com.sincro.sincro_mobile`.
2. **Adicionar impressão digital**, duas vezes:

   SHA-1
   ```
   B6:AD:81:FF:85:8D:72:A7:D7:A2:CF:C8:60:E7:A5:36:7C:0D:4A:1B
   ```
   SHA-256
   ```
   A6:04:39:BD:ED:06:7A:EA:C3:88:19:F3:8C:26:E4:BF:EF:A7:6C:B2:F3:62:9F:34:86:3D:35:8C:A4:74:78:59
   ```
3. **Authentication** → **Método de login**: confirme **Google** e **E-mail/senha** ativados (a
   conta do revisor usa e-mail e senha).
4. **App Distribution** → **Testadores e grupos**: confirme o grupo `testadores-sandbox`.
5. Baixe o `google-services.json` e substitua `mobile/android/app/google-services.json`
   (ou me envie, que eu faço o commit).

## 2. GitHub: segredos de assinatura

Guarde antes uma cópia do `release-key.jks` e das senhas fora do Mac.

Na raiz do repositório:

```bash
base64 -i mobile/android/app/release-key.jks | gh secret set ANDROID_KEYSTORE_BASE64 --env android-release
```

Os três comandos abaixo pedem o valor; copie de `mobile/android/key.properties`
(`storePassword`, `keyPassword`, `keyAlias`).

```bash
gh secret set ANDROID_KEYSTORE_PASSWORD --env android-release
```

```bash
gh secret set ANDROID_KEY_PASSWORD --env android-release
```

```bash
gh secret set ANDROID_KEY_ALIAS --env android-release
```

Com o `google-services.json` novo já na master, gere o build:

```bash
gh workflow run android-release.yml
```

Quando terminar (uns 15 a 20 min), baixe o AAB em GitHub → Actions → Android release → a execução →
**Artifacts**.

**Como saber que funcionou:** a execução leva minutos, não segundos, e tem o artefato `sincro-…`.

Use sempre o AAB do workflow, não o gerado no Mac: o `versionCode` do workflow começa em 1000 e um
envio manual com número diferente atrapalha os seguintes.

## 3. Play Console: primeiro envio

1. Se o app ainda não existe: **Criar app** → "Sincro: rotina e bem-estar", pt-BR, App, Gratuito.
2. Confira **Conteúdo do app** (textos em [ficha-da-loja.md](ficha-da-loja.md)):
   - Declaração do **Health Connect** (pendente).
   - **Segurança dos dados**: incluir Registros de falhas e Diagnóstico, se o Sentry estiver ligado.
3. **Ficha principal**: textos, ícone 512×512, imagem de destaque 1024×500 e 2 a 8 capturas. As
   capturas precisam representar o app real; confira as de `capturas/` antes de usar.
4. **Teste interno** → **Criar nova versão** → aceite a **Assinatura de apps do Google Play** →
   envie o AAB → notas da versão → publicar.
5. Aba **Testadores**: crie a lista de e-mails e copie o link de participação.

## 4. Firebase de novo: chave de assinatura da Play

Sem isto o login funciona no APK do Firebase, mas falha no app baixado da loja.

1. Play Console → app → **Integridade do app** → **Assinatura de apps** → copie SHA-1 e SHA-256 da
   **chave de assinatura do app** (não a de upload).
2. Adicione as duas no Firebase, como na etapa 1.
3. Baixe o `google-services.json` de novo e substitua no repositório.

## 5. Google Cloud: Gmail e Agenda

[console.cloud.google.com](https://console.cloud.google.com) → projeto **sincro-3ac01** →
**Google Auth Platform**.

1. **Público-alvo**: status **Teste**; adicione o e-mail de cada testador (limite de 100).
2. **Branding** → **Domínios autorizados**: `sincro-sandbox.duckdns.org`.
3. **Clientes**: o cliente **Web** (`393611506422-g0ufsk…`) deve ser o mesmo
   `GOOGLE_CLIENT_ID` do `backend/.env` na VPS.

Em modo Teste, a conexão do Gmail expira a cada 7 dias e o testador precisa reconectar. Avise os
testadores. Isso só acaba com a verificação do app pelo Google (fase de produção).

## 6. AdMob

1. **Apps**: o app Android Sincro tem o ID `ca-app-pub-8203324650722374~1392959320` e três blocos
   (banner, intersticial, premiado).
2. **Privacidade e mensagens**: mensagem de consentimento publicada (marcado como feito).
3. **Configurações** → **Dispositivos de teste**: cadastre o aparelho de **cada testador** antes de
   ele instalar. O build de release usa anúncios reais, e cliques de testadores podem suspender a
   conta.
4. Pagamentos: confira se não há verificação de identidade ou endereço pendente.
5. **Só após a produção:** vincular o app à ficha da Play e aguardar a revisão. O `app-ads.txt`
   precisa estar no domínio informado como site na ficha. Até lá a veiculação é limitada, o que é
   esperado.

## 7. Envios automáticos (depois do primeiro AAB)

Siga as seções 2 (Firebase) e 3 (Google Play) de
[build-android.md](../deploy/build-android.md) para criar os segredos
`FIREBASE_SERVICE_ACCOUNT_JSON` e `PLAY_SERVICE_ACCOUNT_JSON`.

## 8. Teste final no celular

Instale pelo link do Teste interno e confira:

- [ ] Login com Google entra (erro 10 = impressão digital faltando, etapa 4)
- [ ] Conectar Gmail traz os e-mails
- [ ] Notificação chega
- [ ] Anúncio aparece com a etiqueta "Test Ad" / "Anúncio de teste"
- [ ] Health Connect pede permissão e abre a política de privacidade

## 9. Produção

Teste fechado com **12 testadores por 14 dias seguidos** (`gh workflow run android-release.yml -f play_track=alpha`)
→ **Painel** → **Solicitar acesso à produção**. Comece o quanto antes, porque é o prazo mais longo.

## 10. Enviar uma versão nova ao Teste interno (rotina)

**Automático (em uso desde 02/12/2026).** A conta de serviço `github-play-publisher` (permissão só de
faixas de teste, só no Sincro) e o segredo `PLAY_SERVICE_ACCOUNT_JSON` do environment
`android-release` fazem o GitHub enviar o AAB sozinho.

1. Commit e push na master com mudança em `mobile/`. O CI roda e, se passar, o **Android release**
   constrói o AAB (código de versão = 1000 + número da execução) e o envia à faixa **interna**.
2. Para escolher a faixa ou reenviar sem mudar código:
   `gh workflow run android-release.yml -f play_track=internal -f firebase=false -f release_notes="..."`
   (faixas: `internal`, `alpha` = teste fechado, `beta`, `production`; produção entra como rascunho).
3. Testar no celular, atualizando pelo link do teste interno.

Primeiro envio automático: execução 47006224117, versão 1010, faixa interna.

**Se o envio falhar:** `The caller does not have permission` = a conta de serviço perdeu a permissão
na Play Console; `versionCode has already been used` = alguém enviou um AAB à mão com código maior.

**Alternativa manual** (se o automático estiver fora): baixar o artefato com
`gh run download <id>`, conferir o SHA-1 `B6:AD:81:FF:85:8D:72:A7:D7:A2:CF:C8:60:E7:A5:36:7C:0D:4A:1B`
com `keytool -printcert -jarfile app-release.aab` e arrastar o `.aab` em Teste interno → Criar nova
versão (o arquivo tem ~67 MB, acima do limite de 10 MB da ferramenta de navegador).
