# Política de Privacidade — Yaguareté

**Última atualização:** 27 de dezembro de 2026  
**Versão:** 1.1  
**Aplicativo:** Yaguareté (Windows / Microsoft Store e instaladores oficiais)  
**Repositório oficial de distribuição:** <https://github.com/fgbkiwi/yaguarete-releases>

Esta Política de Privacidade descreve como o aplicativo **Yaguareté** e o seu serviço auxiliar de ativação tratam dados pessoais, em conformidade com a **Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018)** e com as políticas de privacidade da **Microsoft Store**.

---

## 1. Identificação do Controlador e do Encarregado (DPO)

Para os fins da LGPD (arts. 5º, VI, 9º, III e IV, e 41):

- **Controlador (quanto ao serviço de ativação e licenciamento):** `Fernando Gabriele Bernardes` (publicador `fgbkiwi`)
- **Encarregado pelo Tratamento de Dados Pessoais (DPO):** `Fernando Gabriele Bernardes` (publicador `fgbkiwi`)
- **Canal de contato para privacidade e exercício de direitos:** `fgb3@outlook.com`
- **Repositório público de releases e documentação:** <https://github.com/fgbkiwi/yaguarete-releases>

---

## 2. Arquitetura Local e Separação de Papéis no Tratamento de Dados

O **Yaguareté** é um aplicativo desktop de auxílio à atividade jurisdicional trabalhista executado **localmente no computador do usuário**.

Por essa arquitetura, há uma distinção clara entre duas esferas de tratamento:

1. **Dados tratados pelo Desenvolvedor (Controlador do Serviço de Ativação — somente quando ativado por e-mail institucional):** a ativação por e-mail `@trt10.jus.br` é **opcional**. Caso o usuário opte por ativar o aplicativo com e-mail institucional, o tratamento limita-se estritamente aos dados necessários para verificar o e-mail, emitir e validar a licença de uso, prevenir abusos no servidor de ativação e, quando habilitado, provisionar chave temporária de teste. Caso o usuário escolha **Configurar com minhas próprias chaves em Ajustes**, **nenhum dado pessoal é enviado ao desenvolvedor nem ao serviço de ativação**.
2. **Dados processados localmente no dispositivo do usuário:** autos processuais (PDF/Markdown), decisões anteriores do acervo, orientações de julgamento e redação, minutas geradas, exportações em DOCX, métricas locais de desempenho, áudios de ditado, credenciais do PJe e chaves de API **nunca são enviados ao desenvolvedor**. Quanto aos dados pessoais — inclusive eventuais **dados pessoais sensíveis** (art. 11 da LGPD), como informações sobre saúde, filiação sindical ou origem racial — presentes nos autos judiciais ou no acervo de decisões, o **usuário e/ou o órgão do Poder Judiciário ao qual está vinculado** atuam como **Controladores** (art. 5º, VI, e art. 23 da LGPD), cabendo-lhes escolher os provedores de inteligência artificial (locais ou em nuvem), marcar corretamente processos sob **segredo de justiça** e observar a LGPD e as normativas do Conselho Nacional de Justiça (CNJ) e do respectivo tribunal.

---

## 3. Quais Dados São Tratados, Finalidades e Bases Legais

### 3.1. Dados tratados pelo Serviço de Ativação e Licenciamento (`ativacao.cloud-in-a.com`) — opcional

A ativação por e-mail institucional `@trt10.jus.br` é **opcional**, voltada a magistrados e servidores da Justiça do Trabalho da 10ª Região que desejem ativar a licença institucional e, quando habilitado, receber chave temporária de teste. Quando escolhida, o aplicativo comunica-se com o serviço de ativação apenas durante o processo de ativação e em verificações periódicas de validade/revogação (no máximo uma verificação diária, com período de graça offline de 14 dias).

Caso o usuário opte na tela inicial (ou em **Ajustes → Ativação e licença**) por **Configurar com minhas próprias chaves em Ajustes**, nenhum e-mail é coletado e o aplicativo **não** realiza solicitações de ativação nem verificações de licença no servidor `ativacao.cloud-in-a.com`.

| Categoria de dado | Descrição técnica | Finalidade | Base legal (LGPD) |
|---|---|---|---|
| **E-mail institucional** | Endereço `@trt10.jus.br` informado opcionalmente pelo usuário na tela de ativação | Enviar código de verificação de uso único (OTP), emitir e validar a licença vinculada ao endereço institucional e controlar eventual revogação | Execução de contrato ou procedimentos preliminares (art. 7º, V) |
| **Código de verificação (OTP) em hash** | Código temporário armazenado exclusivamente sob *hash* criptográfico SHA-256 com sal, status de uso e data de expiração (15 minutos) | Comprovar a titularidade do endereço de e-mail institucional durante a ativação | Execução de contrato (art. 7º, V) e segurança/prevenção à fraude (art. 7º, IX) |
| **Metadados da licença** | Identificador único da licença (`jti`), e-mail institucional, datas de emissão e expiração e indicador de revogação; token assinado criptograficamente com Ed25519 | Permitir conferência local e remota da validade da autorização de uso e eventual revogação | Execução de contrato (art. 7º, V) |
| **Endereço IP** | Endereço IP da requisição aos endpoints `/v1/solicitar` e `/v1/confirmar` | Limitação de taxa (*rate limiting*) para prevenir abuso, envio massivo de e-mails e tentativas de força bruta | Legítimo interesse para segurança e prevenção à fraude (art. 7º, IX) |
| **Registro de chave temporária de teste (quando habilitado)** | E-mail institucional, *hash* identificador da chave (`key_hash`), rótulo da chave, datas de criação/expiração, teto de consumo em dólares, mês de referência e status de revogação | Conceder, limitar (uma chave por e-mail e cota mensal) e revogar chave temporária de avaliação na plataforma OpenRouter | Execução de contrato / procedimentos preliminares (art. 7º, V) |

O aplicativo também pode consultar o endpoint público `GET /v1/preset-teste` do serviço de ativação quando o usuário aciona o preenchimento automático de modelos recomendados do OpenRouter, sem envio de dados pessoais do usuário.

### 3.2. Dados armazenados exclusivamente no dispositivo do usuário

Os dados abaixo permanecem sob controle exclusivo do usuário, na pasta local de dados do aplicativo e no cofre de credenciais do sistema operacional, **sem qualquer transmissão ao desenvolvedor**:

- **Documentos judiciais e acervo:** arquivos PDF, Markdown, manifestos, decisões anteriores, catálogo em banco de dados local (`yaguarete.sqlite3`), base vetorial local (`LanceDB`), análises, revisões e minutas exportadas em `.docx`.
- **Configurações e identificação funcional para exportação (`ajustes.json`):** preferências de modelos, orientações do juiz, cabeçalho do órgão julgador, cidade, nome do magistrado e cargo (utilizados apenas na formatação local da minuta `.docx`), além de eventual CPF informado pelo usuário caso opte por habilitar a consulta automática de expedientes no PJe.
- **Credenciais e segredos (Cofre do Sistema Operacional):** chaves de API dos provedores de IA, senha e segredo de autenticação em dois fatores (TOTP) do PJe, chave da Groq (se configurada) e o token assinado da licença ficam armazenados exclusivamente no cofre nativo do sistema operacional (*Windows Credential Manager*, *macOS Keychain* ou *Linux Secret Service*) — jamais em texto puro em arquivos de configuração ou registros (*logs*).
- **Metadados locais da licença e da chave OpenRouter:** arquivos locais `licenca.json` e `openrouter_estado.json` guardam apenas informações de estado (opção pelo modo de chaves próprias ou datas de validade/verificação da licença, teto e saldo estimado da chave), sem armazenar chaves secretas.
- **Métricas locais de desempenho e custos:** o aplicativo grava localmente (no SQLite e em arquivos `desempenho_<maquina>.jsonl`, identificados por um código aleatório local `maquina.id`) tempos de execução, contagem de tokens e estimativas de custo para auditoria operacional do próprio usuário. **Essas métricas não são enviadas ao desenvolvedor.** Ao exportar relatórios de desempenho, o usuário pode escolher o **modo anonimizado**, que substitui o número CNJ por código genérico (`PROC-...`) e remove nomes das partes, caminhos de arquivo e conteúdo jurídico.

### 3.3. O que o Yaguareté NÃO coleta

O Yaguareté **não** coleta nem utiliza:
- telemetria remota de uso, rastreamento comportamental ou *analytics* de terceiros;
- cookies de rastreamento ou identificadores de publicidade;
- dados de geolocalização (GPS), câmera, lista de contatos ou histórico de navegação;
- venda, aluguel ou monetização de dados pessoais sob qualquer forma.

---

## 4. Permissões e Recursos do Dispositivo (Transparência Microsoft Store)

| Recurso / Permissão | Uso no Yaguareté | Controle pelo usuário |
|---|---|---|
| **Microfone** | Utilizado exclusivamente para o recurso opcional de **ditado por voz** nos campos de revisão de diretrizes e minutas. O áudio capturado é processado **apenas em memória** (`BytesIO`), nunca gravado em disco nem registrado em *logs*. | Só é acionado quando o usuário clica no botão de microfone e autoriza o acesso no sistema. Por padrão, a transcrição é 100% local (`faster-whisper`). O envio à nuvem (Groq) começa desligado, exige configuração manual e é bloqueado em processos sob segredo de justiça. |
| **Acesso à Internet / Rede** | Ativação e validação periódica da licença (somente quando o usuário opta pela ativação com e-mail `@trt10.jus.br`); comunicação com os provedores de IA, busca de precedentes ou bases vetoriais **escolhidos pelo usuário**; download sob demanda de modelos/binários locais (Hugging Face e GitHub); consulta pública de enunciados oficiais do TST e calendário do TRT10; consulta opcional ao PJe. | O usuário escolhe livremente entre provedores em nuvem ou execução 100% local (Ollama / `llama.cpp` + LanceDB + BGE-M3 + `faster-whisper`). No modo com chaves próprias e modelos locais, o aplicativo pode operar inteiramente offline; quando ativada por e-mail, a licença opera offline por até 14 dias após a última verificação. |
| **Sistema de Arquivos Local** | Leitura dos PDFs/Markdown e decisões nas pastas escolhidas pelo usuário, gravação do banco de dados local e exportação de minutas `.docx` e relatórios. | Totalmente restrito às pastas selecionadas pelo usuário e ao diretório local de dados do aplicativo. |
| **Cofre de Credenciais do SO** | Guarda segura de chaves de API, token da licença e credenciais opcionais do PJe (*Windows Credential Manager*). | O usuário pode remover chaves, credenciais e licença a qualquer momento pela aba **Ajustes** ou pelo gerenciador de credenciais do sistema operacional. |

---

## 5. Compartilhamento de Dados com Terceiros e Serviços Externos

### 5.1. Operadores vinculados ao Serviço de Ativação (quando ativado por e-mail)

Quando o usuário opta pela ativação com e-mail institucional `@trt10.jus.br`, o Controlador utiliza os seguintes provedores de infraestrutura para operar o serviço de ativação (`ativacao.cloud-in-a.com`), estritamente limitados à finalidade descrita:

- **Hostinger (hospedagem VPS e Hostinger Email / SMTP):** hospedagem da API de ativação e envio transacional do e-mail com o código OTP para o endereço institucional do usuário.
- **Cloudflare (Cloudflare Tunnel / proxy HTTPS):** roteamento seguro e proteção de rede do tráfego HTTPS até o serviço de ativação.
- **OpenRouter, Inc. (somente quando o provisionamento de chave temporária de teste estiver ativo):** criação e eventual revogação de chave temporária de avaliação com limite de gasto e validade, identificando o rótulo da chave com o e-mail institucional do convidado.

### 5.2. Serviços externos configurados diretamente pelo usuário

Quando o usuário configura e habilita integrações opcionais na aba **Ajustes**, o aplicativo estabelece conexão **direta** do computador do usuário com o serviço escolhido (sem passagem pelos servidores do desenvolvedor). Nesses casos, o tratamento de dados pelo serviço externo rege-se pelos termos e políticas de privacidade do respectivo fornecedor:

- **Provedores de modelos de IA e classificadores em nuvem:** OpenRouter, Anthropic, OpenAI, Google (Gemini / Gemini Decision), xAI, Nous Research, TypeSafe AI (Jev) ou outro provedor compatível com a API OpenAI informado pelo usuário. Recebem apenas os textos/trechos necessários à etapa acionada e, se o usuário usar OpenRouter, o aplicativo consulta o catálogo público de modelos e o status da chave (`GET /api/v1/key`).
- **Pesquisa externa de precedentes vinculantes (OpenRouter / Exa):** envia **apenas o enunciado abstrato da questão jurídica**, nunca os autos do processo, com busca restrita a domínios oficiais (`stf.jus.br`, `tst.jus.br`, `csjt.jus.br`, `cnj.jus.br`, `planalto.gov.br`). O aplicativo também acessa diretamente páginas desses domínios oficiais (`jus.br`, `gov.br`, `leg.br`) para conferir literalmente os trechos citados. **Nunca é executada em processos sob segredo de justiça.**
- **Transcrição de voz em nuvem (Groq — opcional, desligada por padrão):** se expressamente ativada pelo usuário com chave própria, envia o trecho de áudio ditado para transcrição (`whisper-large-v3-turbo`), exclusivamente em processos **não** marcados como segredo de justiça.
- **Bases vetoriais e embeddings remotos (opcionais):** xAI Collections, Supabase ou API compatível com OpenAI configurada pelo usuário para armazenar ou consultar vetores/trechos do acervo. O padrão do aplicativo é 100% local (`LanceDB` + `BGE-M3`).
- **Consulta opcional de expedientes no PJe (`pje.trt10.jus.br`):** quando o usuário configura voluntariamente CPF, senha e segredo 2FA (TOTP) e instala o componente opcional (`pje`), o aplicativo utiliza navegador local automatizado em modo **somente leitura** para baixar o arquivo CSV de expedientes do processo diretamente do portal do tribunal, sem alterar nada no PJe e sem enviar credenciais a terceiros.
- **Fontes públicas oficiais sem envio de dados pessoais:** download periódico (a cada 30 dias ou sob demanda) do livro de súmulas/OJs e da tabela de recursos repetitivos no portal do **TST** (`tst.jus.br`) e atualização sob demanda do calendário oficial no portal do **TRT da 10ª Região** (`trt10.jus.br`). Nenhum dado processual ou pessoal é transmitido nessas requisições.
- **Download sob demanda de modelos e binários locais:** download de modelos de embeddings (`BAAI/bge-m3`), modelos de ditado (`faster-whisper`) e modelos de linguagem locais (`.gguf`) a partir do **Hugging Face** (`huggingface.co`), bem como download opcional do executável `llama-server` a partir do **GitHub** (`ggml-org/llama.cpp`). Nenhum conteúdo processual é enviado nesses downloads.

### 5.3. Distribuição pela Microsoft Store

Quando obtido pela **Microsoft Store**, a Microsoft Corporation pode coletar e tratar dados relacionados à conta Microsoft, download, instalação, atualizações, licenciamento da loja e diagnósticos da plataforma, de forma independente e sob a [Declaração de Privacidade da Microsoft](https://privacy.microsoft.com/pt-br/privacystatement).

---

## 6. Proteção Especial para Processos em Segredo de Justiça

Para mitigar riscos de exposição de dados sigilosos ou sensíveis, o Yaguareté implementa salvaguardas técnicas com comportamento ***fail-closed*** (bloqueio por segurança) sempre que um processo é marcado como **segredo de justiça** na Fila:

- todas as etapas com modelos de linguagem e triagem de provas só podem ser executadas com **provedores locais** (ex.: Ollama ou `llama.cpp` em `127.0.0.1`); qualquer tentativa com provedor ou classificador em nuvem é recusada automaticamente;
- o processamento em lote (*Batch API*) em provedores remotos é bloqueado;
- a pesquisa externa de precedentes vinculantes na web não é executada;
- caso a base vetorial ou os embeddings estejam configurados em serviço remoto (`xAI Collections`, `Supabase` ou API em nuvem), a consulta ao acervo é omitida automaticamente com aviso na interface;
- o ditado por voz é forçado para o **motor local** em memória, mesmo que a transcrição em nuvem (Groq) esteja habilitada em Ajustes;
- os enunciados oficiais do TST e o calendário oficial continuam funcionando por residirem em cópia local na máquina.

---

## 7. Transferência Internacional de Dados (Art. 33 da LGPD)

A transferência internacional de dados pode ocorrer em duas situações:

1. **Serviço de ativação e chave de teste (somente quando o usuário opta pela ativação com e-mail `@trt10.jus.br`):** a infraestrutura de hospedagem, envio de e-mail, proxy HTTPS (Hostinger e Cloudflare) e, quando habilitada, a emissão de chave temporária de teste via **OpenRouter, Inc.** podem envolver servidores situados fora do Brasil (como Estados Unidos ou União Europeia), operando sob criptografia em trânsito (HTTPS/TLS) e apenas com o mínimo de dados indispensável (e-mail institucional e metadados técnicos de ativação).
2. **Provedores externos escolhidos pelo usuário:** o envio de dados processuais ou áudios a provedores em nuvem (como Anthropic, OpenAI, Google, xAI, OpenRouter, Nous Research, TypeSafe AI, Groq ou Supabase) ocorre exclusivamente por decisão e configuração do usuário, sujeito às garantias, cláusulas contratuais e políticas de privacidade de cada provedor, nos termos do art. 33 da LGPD.

Usuários que desejarem evitar integralmente qualquer transferência internacional de dados podem optar pelo modo de **chaves próprias** (sem ativação por e-mail) e operar o aplicativo utilizando apenas provedores locais (`Ollama` ou `llama.cpp`), base vetorial local (`LanceDB`), embeddings locais (`BGE-M3`) e ditado por voz local (`faster-whisper`).

---

## 8. Retenção e Eliminação dos Dados (Arts. 15 e 16 da LGPD)

| Conjunto de dados | Onde fica | Prazo de retenção e critério de eliminação |
|---|---|---|
| **Registros de *rate limiting* (IP e e-mail)** | Servidor de ativação | Eliminados automaticamente após **1 hora** (janela deslizante). |
| **Desafios OTP (*hash* do código)** | Servidor de ativação | Validade de **15 minutos**; mantidos apenas para integridade operacional temporária e eliminados periodicamente ou mediante solicitação do titular. |
| **Registro de licença emitida (`jti`, e-mail, validade, revogação)** | Servidor de ativação | Mantido durante a vigência da licença (padrão de 365 dias) e enquanto necessário para controle de revogação, segurança e prevenção à fraude, ou até solicitação de eliminação pelo titular (hipótese em que a licença será revogada). |
| **Registro de chave temporária de teste OpenRouter** | Servidor de ativação | Mantido para controle de cota única por e-mail e cota mensal e para possibilidade de revogação, podendo ser eliminado mediante solicitação do titular após encerramento/revogação da chave. |
| **Autos, acervo, banco SQLite, vetores, ajustes, minutas e métricas locais** | Computador do usuário | Sob controle exclusivo do usuário: podem ser apagados a qualquer momento diretamente na pasta de dados do aplicativo (`%LOCALAPPDATA%\Yaguarete` no Windows ou diretório de dados do usuário no Linux) ou pela desinstalação e remoção da pasta de dados. |
| **Chaves de API, senha/2FA do PJe e token de licença** | Cofre de credenciais do SO | Mantidos até que o usuário os remova na aba **Ajustes**, limpe a licença ou exclua as entradas no Gerenciador de Credenciais do sistema operacional. |

---

## 9. Medidas de Segurança da Informação (Arts. 46 a 49 da LGPD)

O Yaguareté adota medidas técnicas e administrativas voltadas à proteção dos dados pessoais contra acessos não autorizados e situações acidentais ou ilícitas:

- **Isolamento da interface e API local:** o servidor local do aplicativo escuta exclusivamente em `127.0.0.1` (interface de *loopback*, inacessível pela rede externa), realiza validação estrita dos cabeçalhos `Host` e `Origin` (proteção contra *DNS rebinding*) e exige token de sessão exclusivo.
- **Proteção de segredos:** chaves de API, credenciais do PJe e token de licença são armazenados no cofre nativo do sistema operacional, nunca em texto puro em arquivos JSON ou *logs*.
- **Criptografia:** comunicações externas protegidas por HTTPS/TLS; licenças assinadas com criptografia assimétrica **Ed25519**; códigos OTP armazenados exclusivamente em *hash* SHA-256 com sal e comparação em tempo constante.
- **Defesa contra manipulação de autos:** detector em código de instruções embutidas (*prompt injection*) em petições e documentos, com alerta ao usuário.
- **Processamento efêmero de voz:** áudio do microfone mantido apenas em memória durante a transcrição, sem gravação em disco.
- **Comunicação de incidentes:** na hipótese de incidente de segurança envolvendo dados sob controle do serviço de ativação que possa acarretar risco ou dano relevante aos titulares, o Controlador comunicará a **Autoridade Nacional de Proteção de Dados (ANPD)** e os titulares afetados em prazo razoável, nos termos do art. 48 da LGPD e da regulamentação vigente.

---

## 10. Direitos dos Titulares de Dados (Art. 18 da LGPD)

Nos termos dos arts. 18 e 19 da LGPD, o titular dos dados pessoais tratados pelo Controlador do serviço de ativação tem direito a obter, a qualquer momento e mediante requisição gratuita pelo canal indicado na Seção 1:

1. **Confirmação** da existência de tratamento;
2. **Acesso** aos dados pessoais tratados;
3. **Correção** de dados incompletos, inexatos ou desatualizados;
4. **Anonimização, bloqueio ou eliminação** de dados desnecessários, excessivos ou tratados em desconformidade com a LGPD;
5. **Portabilidade** dos dados a outro fornecedor de serviço ou produto, mediante requisição expressa, observados os segredos comercial e industrial e a regulamentação da ANPD;
6. **Eliminação** dos dados pessoais tratados com fundamento no consentimento, quando aplicável, ressalvadas as hipóteses do art. 16 da LGPD;
7. **Informação** sobre as entidades públicas e privadas com as quais o Controlador realizou uso compartilhado de dados;
8. **Informação** sobre a possibilidade de não fornecer consentimento e sobre as consequências da negativa (quando o consentimento for a base legal);
9. **Revogação do consentimento**, quando aplicável (art. 8º, § 5º);
10. **Oposição** ao tratamento realizado com fundamento em uma das hipóteses de dispensa de consentimento, em caso de descumprimento da LGPD;
11. **Peticionamento** em relação aos seus dados perante a **Autoridade Nacional de Proteção de Dados (ANPD)** (<https://www.gov.br/anpd>).

**Como exercer seus direitos:** caso tenha utilizado o serviço de ativação por e-mail institucional, envie solicitação para o canal de contato do Encarregado (DPO) indicado na Seção 1, preferencialmente a partir do endereço institucional `@trt10.jus.br` utilizado na ativação (para comprovação de titularidade e segurança contra solicitações indevidas). As requisições serão respondidas em formato simplificado imediatamente ou por meio de declaração clara e completa no prazo de até **15 (quinze) dias**, contado da data do requerimento (art. 19 da LGPD).

> **Observação sobre dados locais:** em relação aos documentos processuais, decisões, minutas e configurações salvos exclusivamente no computador do usuário, o acesso, correção, exportação e eliminação são realizados diretamente pelo próprio usuário no aplicativo ou no sistema de arquivos local, uma vez que o desenvolvedor não tem acesso a esses arquivos.

---

## 11. Dados de Crianças e Adolescentes (Art. 14 da LGPD)

O Yaguareté é uma ferramenta profissional destinada exclusivamente a magistrados e servidores da Justiça do Trabalho (maiores de 18 anos). O aplicativo e o serviço de ativação **não** são direcionados a crianças ou adolescentes e não coletam intencionalmente dados pessoais de menores. Caso autos processuais submetidos pelo usuário em sua máquina local contenham informações relativas a crianças ou adolescentes, o tratamento desses dados ocorre estritamente no âmbito da atividade jurisdicional sob responsabilidade do usuário/órgão judicial, recomendando-se a marcação do processo em **segredo de justiça** e o uso exclusivo de modelos locais.

---

## 12. Alterações nesta Política de Privacidade

Esta Política de Privacidade poderá ser atualizada para refletir melhorias técnicas no aplicativo, alterações nos serviços integrados ou adequações legais e regulatórias. A versão vigente estará sempre publicada no repositório público `yaguarete-releases`, com indicação da data de última atualização e do número de versão no topo do documento.

---

## 13. Legislação Aplicável

Esta Política de Privacidade é regida pela legislação da **República Federativa do Brasil**, em especial pela **Lei nº 13.709/2018 (LGPD)** e pela **Lei nº 12.965/2014 (Marco Civil da Internet)**.
