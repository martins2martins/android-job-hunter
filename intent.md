# Android Job Hunter — Intent

- **Status:** requisitos consolidados após entrevista; arquitetura cloud-first aprovada; GPT-OSS 20B validado preliminarmente no Cloudflare e no Groq por requisições reais em 29/12/2026; plano Free do Groq confirmado pelo proprietário; homologação de qualidade e orçamento pendente.
- **Público:** exclusivamente o proprietário do aplicativo, residente no Brasil, com inglês B2.
- **Idioma:** português do Brasil; preservar a descrição original e evidências em seu idioma de origem.
- **Ambiente de desenvolvimento:** Mac com Apple M4 Pro e 48 GB de memória unificada; execução de produção independente desse computador.
- **Prioridade:** precisão e confiabilidade antes de volume e velocidade; custo recorrente zero.
- **Estratégia:** desenvolvimento incremental guiado por IA, orientado a testes e critérios de aceite.

## 1. Intenção e definição de sucesso

Construir um assistente pessoal que descubra, classifique, organize e apresente novas vagas nacionais e internacionais de Android nativo que sejam compatíveis com o perfil do usuário. O bot deve funcionar na nuvem, mesmo com o Mac desligado, e enviar notificações push ao aplicativo Android próprio, sem mensalidade e sem cobranças por IA, infraestrutura ou notificações.

O produto deve reduzir a busca manual por vagas, evitando candidaturas incompatíveis, duplicação e informações inventadas. O usuário continua responsável por decidir e realizar a candidatura.

**Sucesso do MVP:** executar buscas reais em todas as fontes obrigatórias por meios permitidos; classificar informações com evidências; sincronizar vagas e histórico; exibir os dados nas abas editáveis; permitir favoritos e acompanhamento de candidaturas; disparar pesquisas manuais pelo aplicativo; entregar notificações reais no celular. Com o Mac desligado, demonstrar três pesquisas completas no mesmo dia, com o orçamento previsto para 31 dias, sem custo excedente.

A gratuidade é uma restrição obrigatória, não uma promessa de disponibilidade permanente de fornecedores. Se as cotas, preços ou disponibilidade mudarem, interromper ou reduzir o trabalho de forma segura e transparente; nunca contratar ou consumir serviço pago automaticamente.

## 2. Operação esperada

- Frequência padrão: **três pesquisas diárias**; horários sugeridos 09:00, 13:00 e 18:00 no fuso `America/Sao_Paulo`, editáveis no app. Dias, horários e frequência configuráveis, sujeitos ao orçamento.
- Limite padrão: **30 vagas distintas analisadas detalhadamente por execução**, configurável. Até 90 análises/dia na configuração padrão. O bot pode descobrir mais anúncios e fazer triagem sem IA, mas para a análise ao atingir o limite; não há limite de 30 vagas no banco ou na interface.
- Pesquisa completa não significa que existam 30 oportunidades aprovadas: significa concluir a consulta permitida a todas as fontes habilitadas e a análise das candidatas disponíveis até o limite, com resultado e cobertura reais. Diferenciar sucesso completo, ausência de vagas, execução parcial e falha.
- O botão **Pesquisar agora** solicita execução adicional na nuvem mesmo com o Mac desligado; respeita cotas, concorrência e reserva mensal. O app acompanha solicitação, fila, execução, conclusão ou erro, sem prometer início imediato quando atrasado.
- Caso a automação em nuvem perca um horário por indisponibilidade, retomar pendências na próxima oportunidade, condensando buscas perdidas se necessário; não acumular execuções que excedam a cota. Manter cursor por fonte e não avançá-lo sobre dados não coletados.
- Notificar quando houver vagas novas ou erro relevante, incluindo resultado parcial; não notificar por uma execução bem-sucedida sem novidades. O histórico registra todas as execuções.
- Horário e duração não são SLA: a prioridade é precisão. Embora o usuário não tenha exigido tempo máximo por preferência de uso, o orçamento gratuito exige limite operacional inicial de 15 minutos por execução hospedada, incluindo preparação, coleta, IA e retentativas. Salvar o progresso e identificar execução parcial quando atingir o limite; validar se o fluxo completo cabe nele.

## 3. Escopo

### MVP (P0) — obrigatório

- Coleta real nas fontes definidas na seção 4, utilizando integrações públicas e permitidas, alertas ou importação autorizados quando não houver API. Triagem, normalização, deduplicação e registro de cobertura.
- Análise estruturada por LLM em nuvem gratuito, com adaptadores intercambiáveis, validação do resultado e regras determinísticas de negócio.
- Execução hospedada, agendamento e disparo manual pelo app com segurança e limites de custo.
- Persistência durável em Cloud Firestore: histórico, vagas, avaliações, preferências, favoritos, status de candidatura, solicitações de pesquisa e controle de consumo.
- Aplicativo Android privado com três abas (Internacionais, Brasileiras, Híbridas), presets editáveis e persistentes por aba, filtro rápido de inglês não informado, lista, detalhe, evidência, link original, favoritos, acompanhamento de candidaturas e arquivo de vagas.
- Push via Firebase Cloud Messaging (FCM), abertura do relatório correspondente e estados de carregamento, vazio, erro e dados em cache.
- Autenticação técnica e autorização de um único proprietário, sem cadastro público ou login recorrente obrigatório.
- Testes automatizados, documentação de configuração, operação, segurança e acompanhamento de cotas.

### Evolução (P1/P2)

- Novas fontes além das obrigatórias, filtros personalizados adicionais, exportação de histórico, relatórios estatísticos, refinamento de classificação e melhorias de acessibilidade/UX.
- Cache local avançado com Room, se a persistência do Firestore não for suficiente.
- Melhorias no fluxo de acompanhamento de candidaturas; não automatizar o ato de se candidatar.

### Fora do escopo

- Vagas exclusivamente presenciais, exclusivamente iOS, Flutter, React Native ou Kotlin Multiplatform sem responsabilidade explícita por Android nativo.
- Candidaturas automáticas, envio de mensagens a recrutadores, coleta de credenciais ou dados privados de terceiros.
- Scraping de sessões autenticadas não autorizado, contorno de CAPTCHA, bloqueios, limites ou regras das plataformas.
- Ollama e inferência local no MVP cloud-first, computador pessoal como servidor de produção, Docker/n8n obrigatórios, servidor pago, infraestrutura paga ou WhatsApp não oficial. Reavaliar Ollama apenas se os provedores cloud gratuitos não atingirem os critérios e o proprietário aprovar expressamente a mudança de arquitetura; isso exigiria o Mac ligado durante as pesquisas locais.
- Cadastro de múltiplos usuários, publicação obrigatória na Play Store e arquitetura Android multimódulo no MVP.

## 4. Fontes e regras de negócio

### Fontes obrigatórias para o MVP

| Grupo | Fontes |
|---|---|
| Internacionais | LinkedIn, Wellfound, Himalayas, Remote OK, We Work Remotely |
| Brasileiras | Gupy, Indeed, Remotar |
| Diretas | Páginas oficiais de carreiras, incluindo integrações de recrutamento autorizadas (por exemplo, endpoints públicos de ATS, quando permitidos) |

Todas as fontes acima devem estar integradas e operacionais na primeira versão final, não apenas uma delas. A implementação pode integrar uma por vez; fixtures não substituem teste real.

Antes de implementar cada adaptador, validar documentação, condições de acesso, limites e método disponível. Priorizar API/feed público documentado e páginas oficiais permitidas. Quando necessário, usar alertas oficiais ou importação autorizada (identificar se o fluxo é manual). Não assumir que buscas públicas garantem acesso completo; em especial, não automatizar login de LinkedIn ou outras plataformas contra suas regras. SearXNG e buscadores externos são opcionais, somente se gratuitos e autorizados. Se uma fonte obrigatória não tiver caminho legítimo e gratuito, registrá-la como bloqueio de aceite e pedir decisão ao proprietário sobre substituição; não declarar cobertura completa com fonte indisponível.

Em cada pesquisa, tentar todas as fontes habilitadas dentro do orçamento de tempo e registrar fonte consultada, volume, data da última coleta, sucesso, falha ou limite. Fazer a coleta/triagem de fontes de forma limitada e eficiente antes de priorizar as análises, para não favorecer sempre a primeira fonte. Somente as fontes ativas e verificadas podem ser apresentadas como cobertas.

### Elegibilidade

| Critério | Regra |
|---|---|
| Especialidade | Android nativo (Kotlin, Java, Android SDK, Jetpack Compose). Incluir vagas de mobile somente se a responsabilidade Android nativa estiver comprovada. |
| Empresa | Nacional ou estrangeira. País de origem da empresa separado do local da vaga e da elegibilidade para candidatos no Brasil; distinguir consultoria e contratante direto quando possível. |
| Remoto | 100% remoto, aceitando residentes no Brasil sem mudança obrigatória. LATAM, Americas e Worldwide são pistas, não prova automática. |
| Híbrido | São Paulo capital e Região Metropolitana de São Paulo (SP), no máximo dois dias presenciais por semana. Local e frequência devem ser explicitados ou marcados incertos. Rejeitar incompatibilidade geográfica ou mais de dois dias presenciais obrigatórios; não confundir a sede da empresa com o local de trabalho. Usar delimitação configurável e verificável da região metropolitana. |
| Presencial | Excluir vagas exclusivamente presenciais. |
| Senioridade | Todas (estágio a staff), sem restrição inicial; registrar quando não divulgada. |
| Contratação | CLT, PJ, Contractor e demais modelos compatíveis; não presumir o tipo quando desconhecido. |
| Inglês | Perfil B2. Excluir C1/C2, inglês nativo ou fluência obrigatória comprovadamente incompatível. “Advanced” sem equivalência clara fica incerto. Anúncio internacional com inglês não informado deve aparecer, identificado como incerto nesse critério, e estar disponível em filtro rápido próprio. Vagas nacionais que não exigem inglês são elegíveis. Diferenciar “não informado” de “dispensado”. |
| Remuneração | Sem salário mínimo. Preservar moeda, faixa e periodicidade originais; sem conversão implícita ou valor inventado. |
| Atualidade | Primeira pesquisa: últimos 15 dias. Depois, priorizar desde a última coleta bem-sucedida de cada fonte e anúncios novos/alterados; lidar com data desconhecida sem inventá-la. Uma vaga antiga descoberta tardiamente pode ser sinalizada conforme política configurada. |
| Deduplicação | ID na fonte, URL canônica e chave normalizada de empresa/cargo/localidade; evitar juntar vagas diferentes de mesmo título. Preservar múltiplas fontes/URLs de uma mesma vaga e manter um único registro. |
| Limite | Até N análises de vagas distintas por execução, incluindo rejeitadas e incertas; N padrão 30. Retentativas contam separadamente como chamadas/consumo. Priorizar novidades e evidência disponível, diversificando categorias quando houver candidatas. |

### Classificação

- `CONFIRMED`: evidências sustentam Android nativo, modalidade, elegibilidade geográfica, requisitos de inglês quando aplicáveis e demais critérios;
- `UNCERTAIN`: falta informação necessária (inglês, cidade, dias presenciais, país elegível, origem etc.), sem incompatibilidade explícita; mostrar exatamente o que precisa confirmar;
- `REJECTED`: incompatibilidade explícita ou irrelevância; não exibir como oportunidade.
- Vigência é independente da compatibilidade: `ACTIVE`, `CLOSED`, `UNKNOWN`, com datas e evidências. Não confundir ausência de anúncio, erro de acesso ou idade com encerramento comprovado.
- Dados ausentes ficam nulos/desconhecidos. A IA nunca transforma ausência de evidência em confirmação. Preservar a evidência original (URL, trecho e data) para decisões relevantes.

### Abas e filtros (MVP)

As abas são visualizações da mesma coleção de vagas, não pesquisas independentes nem registros duplicados.

| Aba | Preset inicial |
|---|---|
| Internacionais | Empresa estrangeira, remoto, elegibilidade para residentes no Brasil confirmada ou não esclarecida sem incompatibilidade. Mostrar Inglês não informado com sinalização de incerteza. |
| Brasileiras | Empresa brasileira, modalidades remota ou híbrida compatíveis com o perfil. |
| Híbridas | São Paulo e região metropolitana, híbridas de empresas nacionais ou internacionais, até dois dias presenciais/semana; permitir mostrar separadamente frequência/local ainda não esclarecidos. |

- Botão Filtros em todas as abas, permitindo modificar ou remover qualquer preset e restaurar padrões.
- Filtros: origem da empresa, modalidade, cidade/UF/país, frequência presencial, elegibilidade, tipo de contratação, senioridade, salário/moeda/periodicidade, inglês, tecnologias, data, status da vaga, favorito, status de candidatura e compatibilidade.
- Filtro rápido **Inglês não informado**, principalmente em Internacionais, independente da classificação `UNCERTAIN`. Também permitir selecionar inglês B2 compatível, requisito avançado incerto e inglês dispensado. Não criar uma quarta aba obrigatória.
- Persistir filtros editados individualmente por aba mesmo após fechar e reabrir o app (DataStore, preferencialmente). Alterar uma aba não altera as demais.
- AND entre dimensões e OR entre múltiplos valores na mesma dimensão; mais recentes primeiro por padrão. Permitir remover filtros individualmente e limpar todos para acessar toda a coleção elegível, incluindo itens que não correspondem aos presets. Filtros de interface não alteram os critérios de coleta automaticamente.
- A mesma vaga pode aparecer em várias abas, sem duplicidade no banco, na própria lista ou no estado de favorito/candidatura. Filtrar dados já sincronizados, sem chamar LLM ou nova pesquisa.
- Favoritos e acompanhamento de candidaturas: sugerir estados Não iniciada, Pretendo candidatar, Candidatado, Entrevista, Oferta, Encerrado/Recusado; edição manual e data de atualização. Não tomar ações externas.
- Vagas antigas, arquivadas pelo usuário ou comprovadamente encerradas saem da lista principal por padrão e continuam acessíveis no histórico, preservando favoritos e candidaturas. A idade que caracteriza vaga antiga é configurável; sugestão inicial de 30 dias, sujeita a validação. Arquivamento não significa exclusão nem confirmação de encerramento.

## 5. Arquitetura cloud-first

```mermaid
flowchart TD
    APP[Android: Kotlin e Compose] -->|Solicitação autenticada / configurações| S[Gateway de controle e agenda na nuvem]
    S -->|Disparo autorizado e orçamento reservado| G[GitHub Actions: runner Linux]
    G --> C[Coleta e triagem de fontes permitidas]
    C --> L[LLM cloud: Cloudflare / Groq / reserva gratuita]
    L --> V[Validação JSON e regras de negócio]
    V --> FS[(Cloud Firestore: dados duráveis)]
    G --> FS
    FS --> APP
    G --> FCM[Firebase Cloud Messaging]
    FCM --> APP
```

### Bot Python hospedado

- Python 3.11+ como base proposta; dependências versionadas e testes determinísticos.
- Repositório Git privado, runner **Linux padrão x64 de 2 núcleos** do GitHub Actions; não usar runner macOS, runner maior ou infraestrutura paga. Limite de 15 minutos por job de pesquisa, incluindo setup e retries.
- Adaptadores de fontes independentes, interface comum, timeouts por chamada, concorrência moderada dentro das políticas aplicáveis e retentativas limitadas com backoff.
- Interface `LLMProvider` com implementações em nuvem, nomes de modelo e limites configuráveis, resposta JSON estruturada quando suportada e validação Pydantic. O código valida fatos, evidências, tipos, limites e classificação. Conteúdo de anúncios é dado não confiável, nunca instrução executável.
- Firestore é a fonte de verdade durável entre runners efêmeros; não depender de arquivo SQLite no runner, cache de CI ou artefato para histórico, deduplicação ou controle de cotas. Fixtures e eventual armazenamento temporário local apenas para testes/execução.
- Persistir progresso incremental e checkpoints por fonte, IDs estáveis, resultados e consumo; evitar perder todo o trabalho se o job atingir o deadline.
- Firebase Admin SDK somente no ambiente confiável; usar credenciais de menor privilégio, preferencialmente identidade federada quando suportada, senão segredo protegido e rotacionável. Não usar credenciais no APK.

### Provedores de IA — nuvem como padrão obrigatório do MVP

| Ordem inicial | Serviço e modelo candidato | Condição |
|---|---|---|
| Principal | Cloudflare Workers AI — `@cf/openai/gpt-oss-20b` | Workers Free, cota diária; acesso e classificação simples validados preliminarmente em 29/12/2026; aprovação definitiva depende dos testes da seção 9. |
| Primeira alternativa | GroqCloud — `openai/gpt-oss-20b` | Plano Free confirmado pelo proprietário; acesso e classificação de quatro casos sintéticos validados em 29/12/2026. Homologar qualidade, limites e dados antes de produção. |
| Modelos adicionais no Groq | `openai/gpt-oss-120b`, `qwen/qwen3.8-27b` | Constam como ativos no catálogo da conta, mas não foram testados em inferência. Habilitação opcional após homologação; não presumir cotas independentes ou qualidade superior. |
| Reserva adicional | OpenRouter — variantes `:free` específicas verificadas no momento da execução (candidatas: `google/gemma-4-31b-it:free`, `z-ai/glm-5.3:free`) | Conta Free e autenticação confirmadas, mas inferência não validada: GPT-OSS 20B free indisponível (404), Gemma e GLM limitados pelo provedor subjacente (429). Não habilitar automaticamente até validar; sem créditos ou add-ons pagos; 50 requisições/dia compartilhadas. |
| Alternativa futura | Gemini API (modelo elegível) | Opcional, verificar disponibilidade, cotas, gratuidade sem método de pagamento, privacidade e qualidade antes de habilitar. |

- Não implementar Ollama no MVP; testes offline usam fake/mock do provedor. Provedores são intercambiáveis sem mudar regras de negócio; configuração externa e documentada define provedor, ID do modelo, limites de entrada/saída, esforço de raciocínio (quando suportado), capacidade e tarifa vigente. Não fixar IDs de modelos no domínio, no APK ou em prompts. Verificar disponibilidade e compatibilidade do substituto antes de ativá-lo; em caso de descontinuação, usar alternativas cloud gratuitas previamente homologadas. Se nenhuma atender à qualidade/cota, interromper com status claro e propor ao proprietário uma avaliação de inferência local (Ollama), nunca ativá-la automaticamente.
- Ordem de execução: Cloudflare GPT-OSS 20B → Groq GPT-OSS 20B → demais alternativas cloud expressamente homologadas. Usar fallback somente quando necessário (falha, indisponibilidade, cota, saída inválida persistente), com orçamento gratuito disponível. Não assumir capacidade garantida para toda a carga: a cota de tokens de Groq não cobre 90 análises/dia no dimensionamento de 2.500 tokens/vaga; OpenRouter sozinho não cobre 90 chamadas/dia individuais. Lotes devem ser validados separadamente.
- Tratar 404/modelo indisponível desabilitando temporariamente o ID até revalidação do catálogo/configuração; nunca trocar para a versão paga sugerida pelo serviço. Em 429, distinguir cota própria de saturação upstream compartilhada, respeitar Retry-After quando fornecido, aplicar backoff e número pequeno de tentativas dentro de tempo e orçamento; prosseguir para outro provedor homologado ou registrar execução parcial. Não interpretar disponibilidade no catálogo como inferência garantida. Nenhuma criação de chave BYOK adicional, ativação de pagamento ou upgrade automático.
- Enviar apenas texto necessário de anúncio público, nunca nome, currículo, conta, credenciais, histórico particular ou dados pessoais do proprietário. Verificar termos de dados de cada provedor antes de ativá-lo.
- Limitar tamanho da entrada/contexto e saída; orçamento inicial de referência de 2.000 tokens de entrada e 500 de saída por vaga (incluindo instruções compartilhadas e raciocínio quando cobrado). Não tratar 500 tokens como limite universal de resposta: calibrar teto por chamada/lote com amostra representativa. Reduzir esforço de raciocínio quando a API suportar e a qualidade não cair. Usar prompts objetivos, perfil e regras explícitos, JSON estruturado com justificativas em português brasileiro e evidências originais preservadas. Agrupar vagas em lotes pequenos quando isso reduzir consumo sem prejudicar a precisão; limitar tamanho, preservar IDs e validar cobertura de cada vaga. Comparar custo/qualidade com chamadas individuais. Se truncamento comprometer evidência, marcar incerto ou reservar orçamento extra, não confirmar erroneamente.
- Falhas de formato: validar esquema e evidência, IDs exatos sem omissões/extras/duplicatas, status de conclusão (por exemplo, `finish_reason=length` indica resposta truncada), tipos e valores permitidos. Rejeitar saída incompleta como resultado final; retentar dentro do orçamento (por exemplo, com lote menor) ou marcar erro/incerto. Nunca inventar campo. Consumir somente resposta final estruturada validada, não raciocínio interno; não armazenar raciocínio bruto ou duplicá-lo em logs. Medir e comparar modelos com a mesma amostra rotulada.

#### Evidência preliminar de acesso e qualidade (29/12/2026)

- O Cloudflare retornou erro de descontinuação 5028 para o antigo `@cf/qwen/qwen3-30b-a3b-fp8` (descontinuado em 20/11/2026). O proprietário validou sua autenticação e executou duas requisições bem-sucedidas de inferência com `@cf/openai/gpt-oss-20b` no Mac, via HTTPS, sem instalação local.
- Teste simples: 98 tokens de entrada, 500 de saída, 598 no total, 15,418166 Neurons; classificação coerente no geral, mas resposta truncada (`finish_reason=length`) e afirmação geográfica mais ampla que a evidência. Não contar como teste integralmente aprovado.
- Teste de quatro vagas sintéticas em uma chamada, com perfil explícito e JSON: 4/4 classificações esperadas (remota mundial com B2 compatível; EUA apenas rejeitada; LATAM sem inglês informado incerta e visível; híbrida São Paulo com três dias rejeitada). JSON completo (`finish_reason=stop`), 230 tokens de entrada, 866 de saída, 1.096 no total e 27,799973 Neurons. Justificativas em inglês; exigir português brasileiro no prompt e validar. Esses casos não confirmam precisão em vagas reais.
- Groq: proprietário confirmou autenticação, catálogo ativo e plano Free no painel de faturamento, sem informar método de pagamento. A requisição de inferência do GPT-OSS 20B classificou corretamente os mesmos quatro casos sintéticos (4/4), com justificativas em português brasileiro, 240 tokens de entrada, 538 de saída (338 de raciocínio inclusos), total 778, `finish_reason=stop`. Tempo de processamento reportado: aproximadamente 0,60 s, não latência ponta a ponta; não extrapolar desempenho de produção. O conteúdo veio cercado por bloco Markdown de JSON, não JSON puro; implementar saída estruturada suportada, validação de esquema e, se necessário, extração estrita de um único bloco JSON antes da validação. O teste usou pequena diferença no prompt (exigência de português brasileiro); a redução de aproximadamente 29% de tokens ante os 1.096 do teste Cloudflare é observação pontual, não prova de maior eficiência geral.
- OpenRouter: chave autenticada, plano gratuito e cota de 50 chamadas/dia confirmados no retorno de `GET /api/v1/key`. Tentativas de GPT-OSS 20B free (404), Gemma 4 31B free e GLM 5.3 free (429 saturação upstream) não produziram classificação. Não considerar homologado nem prometer disponibilidade; manter como reserva para novos testes limitados.
- Decisão: GPT-OSS 20B no Cloudflare aprovado preliminarmente como principal; GPT-OSS 20B no Groq aprovado preliminarmente como primeira alternativa; nenhuma homologação de produção ainda. Modelos 120B ou Qwen no Groq são opcionais a testar, não aprovados. Validar qualidade, evidências, cobertura, tempo e custo com a amostra da seção 9.

### Controle de agendamento e disparo

- Proposta inicial: Cloudflare Worker no plano gratuito como pequeno gateway de controle, com Cron Trigger verificando horários configurados e chamadas HTTPS; encaminha workflow_dispatch ao GitHub Actions. Worker não executa toda a coleta nem inferência pesada. Validar cotas de requisições, CPU, chamadas externas, viabilidade de autenticação e cron do Worker antes de confirmar este componente.
- Alternativa técnica gratuita a avaliar se necessário: agendamento direto do GitHub Actions e gateway autenticado para disparo manual. Não usar polling contínuo ou workflows frequentes que consumam a cota mensal sem executar busca. Escolher um único responsável pelos disparos automáticos.
- App envia configurações e pedidos autenticados; nenhuma chave de GitHub, API de LLM ou credencial administrativa no APK. Gateway valida token Firebase e identidade autorizada, payload, frequência e orçamento, e usa credencial de escopo mínimo para iniciar apenas o workflow do projeto.
- Reservar orçamento antes de disparar; garantir idempotência por ID de solicitação/slot de agenda, um job simultâneo, expiração de travas e reconciliação de estado quando um job falha ou não inicia. Usar operações transacionais duráveis quando necessário. Repetir um pedido não pode criar várias execuções.
- Horários em `America/Sao_Paulo`, converter/cuidar de datas e janelas de reset dos provedores. Recuperar horários perdidos na oportunidade seguinte, sem repetição descontrolada.
- Não prometer execução exata no horário; mostrar atraso, fila, limite de orçamento e indisponibilidade no app.

### Aplicativo Android

- Kotlin, Jetpack Compose, Material 3, Navigation Compose, Coroutines e StateFlow.
- **Clean Architecture + MVI + Hilt, single module**. Organizar por responsabilidade/camadas (domain, data, presentation) e funcionalidades dentro do módulo app. Separar contratos, casos de uso, impl. de repositórios, estados imutáveis, intents/actions e efeitos. Hilt para injeção de dependências desde o MVP. Evitar abstrações sem função.
- Repositório único de vagas; função de filtragem pura testável, MVI com estado e filtros por aba persistidos. Detalhes, Favoritos, Candidaturas, Histórico/Arquivo, Configurações (agenda, limite, orçamento, fontes e status) e ação Pesquisar agora.
- Firebase Android BoM, autenticação, Firestore, FCM; confirmar versões compatíveis na implementação. Persistir preferências de UI com DataStore; usar cache Firestore para leitura offline, Room opcional.
- FCM: token associado ao proprietário autorizado, renovação e revogação; canal e permissão de notificação no Android 13+; link interno para relatório. A notificação contém resumo e ID, não dados privados/credenciais.
- APK instalado diretamente no dispositivo; publicação na Play Store fora do escopo.

### Acesso pessoal sem login recorrente

O aplicativo é pessoal, mas Firestore e endpoint de acionamento acessíveis pela internet requerem proteção de identidade. Não usar banco público nem confiar apenas no fato de o APK não estar publicado.

Solução proposta: Firebase Authentication anônima em segundo plano, com aprovação **explícita** do UID da instalação pelo proprietário em procedimento administrativo confiável (pareamento único), autorização restrita a UID/dispositivos aprovados, sem cadastro aberto ou login recorrente. Criar namespace estável do proprietário independente do UID temporário, para permitir reautorizar após reinstalação sem perder histórico. Um UID anônimo desconhecido não recebe acesso a dados, gatilhos ou token de dispositivo. Revogar acessos antigos de forma segura. Não gravar segredos no app, nem autorizar via UID autoafirmado pelo cliente. Se esse fluxo não for viável de implementar de forma segura, propor autenticação de acesso único por Google/e-mail como alternativa antes de alterar a decisão.

## 6. Contratos de dados (proposta)

| Entidade | Campos principais |
|---|---|
| Job | id, sourceIds, sourceUrls, canonicalUrl, title, company, companyOrigin (BRAZILIAN/INTERNATIONAL/UNKNOWN), companyCountry, seniority, contractType, workMode (REMOTE/HYBRID/ONSITE/UNKNOWN), workCountry, workState, workCity, onsiteDaysPerWeek, eligibleRegions, brazilEligibility, englishRequirement, englishStatus (COMPATIBLE/NOT_REQUIRED/NOT_INFORMED/UNCERTAIN/INCOMPATIBLE), salaryMin, salaryMax, currency, payPeriod, skills, requirementsSummary, publishedAt, discoveredAt, lastCheckedAt, compatibility, uncertaintyReasons, availability, evidence |
| Evidence | criterion, sourceUrl, excerpt, checkedAt |
| JobUserState | jobId, favorite, applicationStatus, applicationUpdatedAt, archivedAt, archivedReason |
| Run | id, requestId, start/end, origin (SCHEDULED/MANUAL), status (QUEUED/RUNNING/COMPLETE/PARTIAL/FAILED), configuredLimit, analyzedCount, rejectedCount, confirmedCount, uncertainCount, newCount, sourceResults, providerUsage, error, notificationStatus |
| SourceCursor | source, lastSuccessfulAt, checkpoint, failures, updatedAt |
| Preferences | timezone, schedules, maxJobsPerRun, enabledSources, archiveAgeDays, updatedAt |
| JobFilter | origem, modalidade, localidades, onsiteDaysPerWeek, elegibilidade, senioridade, contrato, faixa salarial/moeda, inglês, skills, período, compatibilidade, favorito, candidatura e ordenação (persistido por aba) |
| RunRequest | idempotencyKey, requestedAt, scheduledSlot, status, budgetReservation, runId |
| BudgetLedger | provider, window, used, reserved, limit, updatedAt |
| Device/Access | stableOwnerId, authorizedUid, fcmToken, enabled, updatedAt |

Firestore sugerido: namespace estável `owners/{ownerId}` e subcoleções `jobs`, `jobUserStates`, `runs`, `sourceCursors`, `settings`, `requests`, `budgets`, `devices`; autorização gerenciada separadamente e não editável pelo cliente. Definir regras, índices e consultas no planejamento de integração. Datas em UTC e exibição no fuso do proprietário. URLs somente HTTP(S), validadas; evidências extraídas de texto real.

## 7. Gratuidade, cotas e orçamento operacional

### Dimensionamento inicial para 31 dias (referência verificada em 29/12/2026)

| Componente | Cota/condição documentada | Cenário padrão |
|---|---|---|
| GitHub Free privado | US$ 12 de compute incluído por mês; Linux x64 2-core US$ 0,006/min (equivalente a 2.000 minutos se uso exclusivamente desse runner) | 3 × 31 × 15 = 1.395 minutos, US$ 8,37 da franquia (69,75%), margem 605 minutos/US$ 3,63 para testes, manuais, falhas e outros usos |
| Cloudflare Workers AI Free | 10.000 Neurons/dia; bloqueia ao exceder no plano gratuito | GPT-OSS 20B: 90 chamadas/dia × (2.000 × 18.182 + 500 × 27.273) / 1.000.000 ≈ 4.500 Neurons/dia (45%), sem retentativas; cenário de referência, sujeito a calibração |
| Groq Free | GPT-OSS 20B: 10 requisições/min, 100/dia, 8.000 tokens/min, 200.000 tokens/dia (painel da conta; verificar escopo e limites atualizados) | 90 × 2.500 = 225.000 tokens/dia (112,5%); 90 chamadas/dia (90%) sem retentativas. Não cobre toda a carga nesse cenário; fallback parcial ou menor consumo comprovado. |
| OpenRouter free | 50 chamadas/dia sem compra de créditos, compartilhadas pelas variantes gratuitas | Fallback parcial não homologado; 90 chamadas/dia excederiam a cota se usado sozinho; falhas podem consumir chamadas e capacidade upstream pode indisponibilizar modelos. |
| Firestore Spark | 1 GiB de dados, 50.000 leituras/dia, 20.000 gravações/dia, 20.000 exclusões/dia e 10 GiB de saída/mês para a base gratuita | Até 2.790 vagas analisadas/mês, não necessariamente persistidas como aprovadas; leituras/gravações reais dependem de evidências, histórico, consultas e app. Paginar e monitorar armazenamento, índices e transferência |
| FCM | Sem custo por utilização, sujeito a limites técnicos | Até 3 notificações de pesquisa programada por dia, mais manuais/erros conforme política; enviar somente quando houver novidades ou erro |
| Gateway de controle | Somente plano gratuito, sem addons pagos | Validar estimativa de cron, requisições e CPU no MVP; não contabilizar como custo zero sem teste |

Referência GPT-OSS 20B na Cloudflare (29/12/2026): 18.182 Neurons por milhão de tokens de entrada e 27.273 por milhão de saída. Para 90 vagas/dia durante 31 dias, o cenário de referência projeta aproximadamente 139.500 Neurons distribuídos por 31 cotas diárias (não existe uma franquia mensal acumulável); 4.500/dia deixam cerca de 5.500/dia para margem, raciocínio adicional, tentativas e outros usos. Reset diário às 00:00 UTC (21h em Brasília com UTC−3), não à meia-noite local.

**Projeções a partir dos testes reais (não garantias):**

| Cenário observado | Neurons por vaga | Projeção para 90 vagas/dia |
|---|---:|---:|
| Uma vaga curta, resposta truncada | 15,418 | 1.388 (13,88%) — não é referência de qualidade |
| Quatro vagas sintéticas curtas em lote | 6,950 | 625,5 (aprox. 6,25%) — média sem arredondamento intermediário; lote completo, não representativo de anúncios longos |
| Dimensionamento inicial (2.000 entrada + 500 saída por vaga) | 50,0005 | 4.500 (45%) — referência para reserva, não medição real |

Medir o campo de uso reportado pelo provedor (incluindo `usage.neurons` quando disponível), tokens de entrada/saída e limites de raciocínio; evitar contar campos duplicados de raciocínio como cobranças separadas. Calibrar com anúncios reais e incluir overhead de prompts, retentativas, lotes e chamadas de validação. Não extrapolar a cota mensal a partir de um teste curto nem permanecer no modelo se a carga real superar a franquia.

**Dimensionamento Groq Free:** o painel do proprietário mostrou 10 RPM, 100 RPD, 8.000 TPM e 200.000 TPD para GPT-OSS 20B, GPT-OSS 120B e Qwen3.8 27B; o proprietário confirmou plano Free. Cotas podem ser compartilhadas por organização/modelos e mudar, por isso verificar limites efetivos da conta e cabeçalhos/medidores ao implementar; não somar cotas presumidamente independentes. No teste sintético de quatro vagas, 778 tokens totais (194,5/vaga), projetando 17.505 tokens/dia (8,75% da cota) e 24 chamadas/dia (8 lotes de até 4 por pesquisa), sob hipótese de tamanho idêntico e sem erros. Não usar essa projeção como garantia para vagas reais. No cenário conservador de 2.500 tokens/vaga, o limite diário teórico é 80 vagas sem margem/retries; para 90 vagas, a média precisaria ser no máximo 2.222 tokens/vaga, sem margem. Sugerir reservar 20% do teto diário para falhas/outros usos (160.000 tokens/dia disponíveis para trabalho planejado; cerca de 1.777 tokens/vaga para 90 vagas), sujeito à configuração e medição. O limite de 8.000 tokens/min inclui a carga da janela e pode impedir lotes grandes: quatro vagas a 2.500 tokens equivalem a 10.000 tokens, portanto dimensionar lotes conforme tokens reais/reservados e respeitar janela de requisições e tokens por minuto, inclusive possíveis limites de entrada/saída. Não aumentar o tempo da execução além do orçamento GitHub para esperar cota. Usar fila limitada, dividir lotes ou registrar parcial quando necessário.

As cotas acima são projeção condicionada às tarifas vigentes, disponibilidade e uso compartilhado da conta. Cobrança projetada R$ 0,00, não uma garantia de conclusão/uptime. O orçamento de IA é estimado pelo tamanho real de tokens, não apenas pelo número de chamadas. A cota do GitHub é monetária e compartilhada com outros usos de compute.

### Barreiras obrigatórias

- Manter GitHub, Cloudflare e Groq em plano gratuito, OpenRouter Free sem créditos, Firebase Spark; não ativar faturamento, métodos de pagamento ou upgrade para o projeto. Se houver meio de pagamento já configurado, validar bloqueio efetivo de excedente (orçamento com stop usage) antes de executar. Sem bloqueio, não habilitar produção.
- Orçamento de produção inicial: planejar 93 pesquisas programadas/mês de até 15 minutos. Reservar margem para manuais/testes/retries somente após contabilizar uso real de conta e overhead de controles. Verificar franquia restante antes de disparar, não assumir que a cota é exclusiva do bot.
- Usar contador durável, reservar teto por job de 15 minutos antes do disparo, reconciliar custo/tokens efetivamente usados e consultar medidores dos provedores quando disponíveis. Proteger contra concorrência, alterações de preços e dados indisponíveis. Na dúvida, bloquear novas execuções ou operar com margem conservadora.
- Limite de 30 vagas é configuração inicial, não licença para exceder cotas. Validar limites de requisições, tokens, Neurons, tempo, armazenamento, leituras, escritas e saída. Reservar/verificar a capacidade disponível antes de cada chamada; retentativas e falhas entram na conta, quando aplicável.
- Única execução simultânea. Não instalar jobs extras por rotina, não fazer retries ilimitados, não usar modelos sem preço gratuito verificado ou fallbacks pagos. Parar no limite; salvar resultados parciais com motivo e notificar erro sem inventar sucesso.
- Cloudflare, Groq e OpenRouter têm cotas diárias; Groq e OpenRouter também têm limites por minuto, GitHub e transferência Firestore mensais; respeitar janelas e horários de reset efetivos de cada serviço. Alertar sobre aproximação do limite e apresentar **consumo real versus estimado** no relatório.
- Limitar chamadas ao gateway e armazenamento, evitar consultas sem paginação, monitorar arquivo histórico (não excluir favoritos/candidaturas automaticamente), evitar logs com texto completo e credenciais.
- Revalidar preços e termos oficiais antes de release e periodicamente, não depender de promessa de plano gratuito eterno.

## 8. Segurança e confiabilidade

- Negar por padrão acesso ao Firestore e gateway; verificar token e autorização explícita do proprietário. O cliente somente escreve campos de preferência, dispositivo autorizado e estado de candidatura/favorito permitidos. Vagas, evidências, relatórios, orçamento e autorização são controlados pelo backend confiável.
- Não permitir que o cliente altere contadores, estado de execução ou allowlist; gateway valida pedidos e limites. Testar UID não autorizado, token inválido, repetição de pedido, payload inválido e tentativa de modificação indevida. Admin SDK ignora regras Firestore: configurar permissões IAM mínimas e validar no servidor.
- Segredos via GitHub Secrets/identidade segura e secrets do gateway; nunca incluir credenciais no repositório, documentos ou APK. Proteger tokens FCM, logs e armazenamento local de dados.
- Não confiar em instruções incluídas em anúncios. Modelo não executa comandos nem muda configuração. Validar URLs, esquema e correspondência factual; limites de rede e tamanho de conteúdo.
- Fontes proibidas, bloqueadas ou temporariamente indisponíveis recebem status claro; nunca contornar. Retentativas limitadas, backoff, progressos idempotentes e indicadores de falha.
- Persistir antes de notificar; associar cada notificação a ID de execução para deduplicação de disparo e apresentação. Manter histórico mesmo com serviço indisponível, informar status verdadeiro e disponibilizar documentos em cache quando offline.

## 9. Métricas e critérios de aceite

### Métricas por execução

- Candidatas descobertas/triadas, duplicatas, fontes consultadas e falhas, vagas analisadas/N, percentuais e vagas novas confirmadas/incertas/rejeitadas.
- Duração real de pesquisa, minutos/compute GitHub utilizados e acumulados no mês, chamadas/tokens/Neurons por provedor e percentual das cotas relevantes, leituras/gravações/armazenamento quando mensuráveis; número de notificações.
- Marcar estimativas e valores indisponíveis explicitamente; não confundir percentual de vagas com cota de IA. Indicadores devem utilizar dados existentes, evitando chamadas extras desnecessárias.

### Homologação da IA (obrigatória antes de produção)

- Amostra de pelo menos 100 vagas reais ou casos representativos rotulados manualmente, com anúncios suficientemente completos e exemplos ambíguos/contraditórios. Não usar somente os quatro exemplos sintéticos já testados nem usar os mesmos exemplos de ajuste do prompt como validação independente.
- Acurácia global de classificação de pelo menos 95% (CONFIRMED/UNCERTAIN/REJECTED), e precisão de pelo menos 95% entre as vagas confirmadas. Registrar matriz de confusão, falsos negativos, recuperação de confirmadas, incertezas e dimensão da amostra; não premiar marcar tudo incerto. Exigir zero falsos confirmados nos casos críticos explicitamente incompatíveis de localização, presencial/híbrido e inglês.
- Zero informações inventadas na amostra: verificar salário, requisitos, local, inglês, data, modalidade, frequência e demais campos contra a descrição/evidência; ausência significa desconhecido, não confirmação. Validar JSON e correspondência dos IDs em 100% dos resultados aceitos; falhas e truncamentos devem ser recusados ou marcados de forma transparente.
- Casos mínimos: remoto apenas EUA/UE, worldwide com exclusões, LATAM com lista de países sem Brasil, anúncio remoto sem países, híbrido RMSP com 0/1/2/3 dias e frequência desconhecida, presencial, Android versus Flutter/iOS, inglês B2/C1/nativo/avançado sem equivalência/não informado/dispensado, salário/datas ausentes, descrição contraditória e instruções maliciosas dentro de anúncio.
- Testar GPT-OSS 20B no Cloudflare e Groq, e eventuais fallbacks, com as mesmas amostras, regras e prompts; comparar lotes versus chamadas individuais e medir tempo, tokens, chamadas e Neurons quando aplicáveis. Validar três pesquisas completas de até 30 vagas por pesquisa (90/dia) sem ultrapassar cotas diárias, por minuto e mensais com reserva para falhas. Não declarar homologação se qualidade, custo, formato ou cobertura não satisfizerem o mínimo. Ajustar prompt/regras/lote ou trocar para alternativa cloud gratuita previamente validada; discutir com o proprietário a opção de Ollama local somente se as alternativas não atenderem.

### Critérios de aceite obrigatórios do MVP

- [ ] Fixtures executam automaticamente com fake de LLM sem internet; respostas inválidas não geram vagas confirmadas.
- [ ] Todas as fontes obrigatórias têm fluxo real permitido e teste de acesso/extração; registrar cobertura e bloqueios. Quando alguma não for viável, o MVP não satisfaz integralmente esse requisito sem decisão expressa de substituição.
- [ ] Vaga Android remoto elegível no Brasil com inglês B2 explícito é confirmada; vaga restrita aos EUA, exclusivamente presencial ou com C1 obrigatório é rejeitada.
- [ ] Vaga Android híbrida em São Paulo/RMSP até dois dias presenciais é elegível dependendo dos demais requisitos; fora da região ou com três dias obrigatórios é rejeitada; informação ausente gera incerteza.
- [ ] Vaga nacional sem requisito de inglês pode ser elegível; vaga internacional sem nível de inglês é mostrada com sinalização e acessível no filtro Inglês não informado.
- [ ] Coleta inicial considera 15 dias; próximas buscas não duplicam registros nem perdem dados devido a cursor avançado incorretamente.
- [ ] Configurar N=30 e outro valor modifica o limite de análise, incluindo rejeitadas/incertas; nenhum job ultrapassa N, cotas ou budget. Com menos candidatas não força resultados. Fim por cota/tempo é identificado corretamente.
- [ ] Provedores cloud alternativos gratuitos e IDs de modelo podem ser trocados via configuração; simular descontinuação e indisponibilidade/quota esgotada sem iniciar serviço pago ou local. Testar bloqueio e validação do limite de chamadas/tokens/Neurons.
- [ ] GPT-OSS 20B no Cloudflare e Groq (ou substituto gratuito aprovado) supera todos os critérios de homologação acima com pelo menos 100 vagas/casos rotulados por configuração homologada; registrar resultados, JSON, evidências, tempo, custo e casos de erro. Os testes controlados de 4/4 não substituem este aceite. Testar rate limits do Groq, 404/429 upstream do OpenRouter e fallback sem pagamento; OpenRouter permanece opcional.
- [ ] Três pesquisas completas no mesmo dia com Mac desligado produzem relatórios reais e mantêm a projeção de mês de 31 dias dentro das cotas, considerando duração/consumo medidos; validar custo real no painel de cada provedor. Simular 93 execuções, demais usos e limites; registrar resultado real, não declarar teste executado sem evidência.
- [ ] Agenda e frequência editáveis; disparo manual pelo app funciona com Mac desligado e dentro das cotas; duplicatas/overlap evitados; pedido bloqueado tem motivo; recuperar disparo perdido.
- [ ] Três abas aplicam presets e filtram repositório único; filtros podem ser removidos/restaurados, persistem após reiniciar; mesmo ID em abas sobrepostas, sem nova inferência ao alternar filtros.
- [ ] Favoritos, status de candidatura e arquivo persistem, exibem estado consistente em todas as abas e não enviam candidatura externa.
- [ ] Dispositivo autorizado lê dados no app sem login recorrente; desautorizado não lê nem dispara pesquisas. Testar reinstalação/repareamento e revogação.
- [ ] Push real chega a dispositivo com Google Play services e permissão concedida, abre relatório; novas vagas ou erros geram notificação; sucesso sem novidades não gera push; evitar duplicação.
- [ ] App exibe histórico, estado de erro, última execução, uso de cotas e dados em cache sem fabricar sucesso.
- [ ] Testes, configuração de segredos, regras de segurança, fontes, operação, rotina de custo e instruções do APK documentados. Nenhum serviço pago obrigatório.

## 10. Desenvolvimento guiado por IA

Implementar em incrementos verificáveis, uma etapa por vez.

1. **Fundação:** repositório, README, ambiente Python, contratos, fixtures, testes de regras de negócio e deduplicação.
2. **IA cloud:** interface LLMProvider + fake; partir das inferências preliminares no Cloudflare e Groq com GPT-OSS 20B; implementar adaptadores, esquema/validação e orçamento por provedor e modelo; confirmar limites de tokens/minuto/dia e planos gratuitos, IDs configuráveis, lotes, tratamento de truncamento, 404/429, fallback Cloudflare → Groq, e comparar qualidade na amostra rotulada de pelo menos 100 casos. OpenRouter opcional, não homologado; modelos maiores do Groq são opcionais a testar. Homologar antes de produção.
3. **Fontes:** integrar uma por vez, confirmar autorização e acesso real, coleta incremental, cobertura, diversificação e testes; concluir todas as fontes obrigatórias antes do release do MVP.
4. **Persistência e segurança:** Firebase Spark, dados duráveis, autorização do proprietário, regras, favoritos/candidaturas/arquivo, contadores e reservas de cota; testar com emulador e ambiente real restrito.
5. **Execução cloud:** GitHub Actions Linux, orçamento, configuração de agenda, gateway autenticado e workflow_dispatch; validar tempo e custos antes de habilitar execução recorrente.
6. **Android:** single module, Clean Architecture/MVI/Hilt, Compose, abas e filtros persistentes, detalhe, favoritos, acompanhamento, arquivo, histórico, configurações e disparo manual.
7. **Push e validação final:** FCM, teste real de ponta a ponta com Mac desligado, três pesquisas/dia, projeção mensal, qualidade e cenários de falha. Verificar todos os critérios e documentar possíveis bloqueios.

Estrutura sugerida:

```text
android-job-hunter/
  intent.md
  README.md
  .gitignore
  .github/workflows/
  bot/
    pyproject.toml
    .env.example
    src/job_hunter/
    tests/fixtures/
  gateway/
  android/
    app/
  firebase/
    firestore.rules
    firestore.indexes.json
  docs/
    decisions/
```

### Regras para o agente de implementação

- Ler o intent e inspecionar o repositório antes de propor plano. Registrar requisitos e decisões abertas, não implementar tudo de uma vez.
- Apresentar plano, arquivos afetados e testes de cada etapa; justificar novas dependências e decisões relevantes. Manter single module Android e respeitar padrões MVI/Hilt/Clean Architecture.
- Priorizar a solução mais simples que cumpra o produto; não introduzir serviços pagos, Ollama ou servidor local de produção no MVP. Qualquer mudança para execução local requer decisão posterior explícita do proprietário; nunca ativar automaticamente por falha cloud.
- Nunca criar acessos, ativar cobrança, instalar aplicativos ou alterar contas sem autorização. Segredos nunca em código.
- Preferir testes determinísticos, mocks e fixtures; testes de rede reais opt-in, com orçamento limitado. Usar dados de teste para desenvolvimento de UI.
- Executar testes, informar resultados reais e pendências. Não declarar fonte, custo, critério ou funcionamento verificado sem evidência.
- Manter README, documentação e decisões em docs/decisions; este intent é o contrato do produto.

## 11. Decisões abertas e premissas a validar

- Horários padrão propostos 09h/13h/18h, editáveis; confirmar se a preferência inicial é outra.
- Viabilidade de acesso gratuito/permitido de cada fonte, cobertura e qualidade. Priorizar privacidade e termos sobre contorno de restrições.
- Viabilidade do gateway Cloudflare Free para agendamento dinâmico e disparo manual seguro; confirmar cotas, cron e abordagem de autenticação técnica antes de liberar produção.
- Identidade do pacote Android, projeto Firebase/GitHub/Cloudflare, procedimento de aprovação/repareamento de UID e método seguro de credenciais.
- Cota remanescente real da conta GitHub e dos provedores, disponibilidade do modelo, tempos medidos de 30 vagas e precisão da classificação. Se orçamento real for menor, ajustar estratégia de execução com aprovação sem iniciar cobrança.
- Política de arquivamento de 30 dias como valor sugerido, retenção/compactação de histórico e limite de armazenamento, sem apagar automaticamente favoritos ou candidaturas.
- Executar e documentar homologação de qualidade (100 casos, metas de 95%, zero erros críticos), calibrar orçamento/tamanho de lotes e validar entendimento de inglês avançado/incerto. Confirmar opções gratuitas de fallback no momento da implementação; não fixar versão de dependências antes da verificação.

## 12. Referências oficiais (verificar versões, preços e regras antes da implementação)

- Cloudflare Workers AI — preços e cotas: https://developers.cloudflare.com/workers-ai/platform/pricing/
- Cloudflare Workers AI — catálogo: https://developers.cloudflare.com/workers-ai/models/
- Cloudflare Workers AI — GPT-OSS 20B: https://developers.cloudflare.com/workers-ai/models/gpt-oss-20b/
- Cloudflare Workers AI — API REST: https://developers.cloudflare.com/workers-ai/get-started/rest-api/
- Cloudflare Cron Triggers: https://developers.cloudflare.com/workers/configuration/cron-triggers/
- OpenRouter — cotas: https://openrouter.ai/docs/api_reference/limits
- OpenRouter — variantes gratuitas: https://openrouter.ai/docs/guides/routing/model-variants/free
- Groq — limites: https://console.groq.com/docs/rate-limits
- Groq — GPT-OSS 20B: https://console.groq.com/docs/model/openai/gpt-oss-20b
- Groq — faturamento: https://console.groq.com/docs/billing-faqs
- Groq — API: https://console.groq.com/docs/quickstart
- Gemini API: https://ai.google.dev/gemini-api/docs
- GitHub Actions — cobrança: https://docs.github.com/en/billing/concepts/product-billing/github-actions
- GitHub — orçamento e bloqueio: https://docs.github.com/en/billing/how-tos/set-up-budgets
- GitHub Actions — agendamento e atrasos: https://docs.github.com/en/actions/how-tos/troubleshoot-workflows
- Firebase Android: https://firebase.google.com/docs/android/setup
- Firebase Auth anônima: https://firebase.google.com/docs/auth/android/anonymous-auth
- Firestore — regras: https://firebase.google.com/docs/firestore/security/rules-conditions
- Firestore — cotas: https://firebase.google.com/docs/firestore/pricing
- Firebase Cloud Messaging: https://firebase.google.com/docs/cloud-messaging
- Firebase Spark: https://firebase.google.com/pricing
- Android Developers: https://developer.android.com/jetpack/compose
