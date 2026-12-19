# Especificação do MVP — Soft-Agent

## A. Introdução

### Objetivo

Este documento consolida os requisitos confirmados do MVP do Soft-Agent e serve de base para análise e arquitetura. Ele não aprova tecnologias ou modelos ainda pendentes.

### Contexto

O Soft-Agent é uma extensão VS Code com chat lateral e backend híbrido para mentoria de Engenharia de Software em Java. O princípio central é ensinar o desenvolvedor a compreender e construir software, em vez de aplicar soluções automaticamente.

### Escopo

A especificação cobre cadastro e autorização de projetos, análise manual e orientada a eventos, contexto de código e documentação, assistência pedagógica, privacidade, refatoração assistida e operação offline parcial.

### Terminologia

- **Desenvolvedor:** usuário humano que controla ações e autorizações.
- **Extensão VS Code:** cliente que interage com o workspace e apresenta resultados.
- **Backend:** componente que orquestra análises e integra provedores de IA.
- **Provedor de IA:** serviço externo ou mecanismo configurável usado para geração assistida.
- **Análise local:** processamento realizado pela extensão ou backend sem depender de IA externa.
- **Envio externo:** transmissão de conteúdo de código ou contexto a serviço externo.
- **Alteração aplicada:** mudança escrita no workspace; não é permitida sem aprovação.

## B. Atores

| Ator | Responsabilidade |
|---|---|
| Desenvolvedor | Configura, autoriza, revisa e decide |
| Extensão VS Code | Identifica o workspace, eventos e contexto autorizado |
| Backend | Orquestra solicitações e integra o núcleo pedagógico |
| Provedor de IA | Produz respostas quando explicitamente configurado e autorizado |
| Ferramentas locais de análise | Examinam Java e sinalizam evidências conforme suas capacidades |

## C. Requisitos funcionais

### RF001 — Identificar workspace

- **Descrição:** a extensão deverá identificar automaticamente o workspace aberto e o projeto Java associado.
- **Prioridade:** Must
- **Origem:** análise de projetos e segurança.
- **Aceite:** o projeto é identificado sem iniciar varredura global; o usuário visualiza o resultado antes do cadastro.

### RF002 — Confirmar cadastro

- **Descrição:** o desenvolvedor deverá confirmar o cadastro do projeto antes da análise.
- **Prioridade:** Must
- **Origem:** decisão 5 de análise de projetos.
- **Aceite:** sem confirmação, não ocorre análise nem transmissão.

### RF003 — Autorizar workspace

- **Descrição:** o desenvolvedor deverá conceder e poder revogar acesso ao workspace.
- **Prioridade:** Must
- **Origem:** privacidade e segurança.
- **Aceite:** o estado de autorização é explícito e a revogação interrompe novas leituras e envios.

### RF004 — Foco no arquivo aberto

- **Descrição:** a análise manual deverá usar o arquivo aberto como contexto principal.
- **Prioridade:** Must
- **Origem:** análise de projetos.
- **Aceite:** o arquivo aberto é destacado na solicitação e não ocorre varredura global.

### RF005 — Consultar referências relacionadas

- **Descrição:** a extensão poderá abrir ou consultar arquivos relacionados por necessidade comprovada, como imports, assinaturas e interfaces.
- **Prioridade:** Should
- **Origem:** análise de projetos.
- **Aceite:** o usuário pode visualizar quais arquivos adicionais serão usados.

### RF006 — Consultar documentação temporária

- **Descrição:** o usuário poderá selecionar documentos existentes como contexto temporário da sessão.
- **Prioridade:** Should
- **Origem:** documentação e contexto temporário.
- **Aceite:** documentos são associados à sessão atual e não criam memória persistente.

### RF007 — Configurar backend

- **Descrição:** o desenvolvedor poderá informar o endereço do backend.
- **Prioridade:** Must
- **Origem:** arquitetura híbrida.
- **Aceite:** backend não configurado não impede a apresentação das capacidades locais implementadas.

### RF008 — Configurar provedor de IA

- **Descrição:** o desenvolvedor poderá configurar o provedor de IA utilizado, começando pela API da OpenAI.
- **Prioridade:** Must
- **Origem:** IA e provedores.
- **Aceite:** a chave é individual e não é registrada em código-fonte ou compartilhada.

### RF009 — Modo adaptativo

- **Descrição:** o usuário poderá escolher níveis consultivo, assistido e de refatoração assistida.
- **Prioridade:** Must
- **Origem:** identidade e comportamento.
- **Aceite:** o comportamento muda conforme o modo sem alterar arquivos automaticamente.

### RF010 — Nível de explicação

- **Descrição:** o usuário poderá configurar o nível de detalhamento das explicações.
- **Prioridade:** Should
- **Origem:** identidade e comportamento.
- **Aceite:** o modo selecionado é apresentado na interação e utilizado na resposta.

### RF011 — Analisar Java manualmente

- **Descrição:** o desenvolvedor poderá solicitar análise do arquivo Java aberto.
- **Prioridade:** Must
- **Origem:** linguagem e análise obrigatórias.
- **Aceite:** Java SE, Spring Boot e tecnologias corporativas são processáveis dentro das capacidades declaradas.

### RF012 — Receber análise orientada a eventos

- **Descrição:** a extensão poderá iniciar análises por abertura, salvamento, alteração relevante, solicitação manual ou monitoramento configurado.
- **Prioridade:** Should
- **Origem:** eventos e proatividade.
- **Aceite:** somente eventos habilitados pelo usuário podem disparar análise.

### RF013 — Evitar redundância

- **Descrição:** o sistema deverá reduzir processamento repetido e notificações excessivas.
- **Prioridade:** Should
- **Origem:** eventos e proatividade.
- **Aceite:** alterações sem mudança relevante não geram nova análise; limites quantitativos devem ser validados na arquitetura.

### RF014 — Recomendações pedagógicas

- **Descrição:** cada recomendação deverá explicar conceito, evidência, alternativas e trade-offs.
- **Prioridade:** Must
- **Origem:** identidade e comportamento.
- **Aceite:** recomendações exibem justificativa e não afirmam opiniões como fatos.

### RF015 — Reconhecer boas práticas

- **Descrição:** o agente deverá indicar práticas positivas além de problemas.
- **Prioridade:** Must
- **Origem:** identidade e comportamento.
- **Aceite:** a resposta pode apresentar uma seção explícita de práticas positivas.

### RF016 — Classificar achados

- **Descrição:** o agente deverá separar problema objetivo de opinião ou sugestão de estilo.
- **Prioridade:** Must
- **Origem:** identidade e comportamento.
- **Aceite:** cada achado é identificado com uma categoria e evidência, quando aplicável.

### RF017 — Propor múltiplas alternativas

- **Descrição:** o agente poderá apresentar alternativas pertinentes, vantagens, desvantagens e complexidade.
- **Prioridade:** Should
- **Origem:** refatoração.
- **Aceite:** uma proposta que envolva decisões relevantes inclui pelo menos comparação entre alternativas ou uma justificativa clara.

### RF018 — Gerar diff revisável

- **Descrição:** alterações propostas deverão ser preparadas como diffs sem serem aplicadas automaticamente.
- **Prioridade:** Must
- **Origem:** refatoração.
- **Aceite:** o usuário visualiza o diff completo ou um resumo fiel antes da ação.

### RF019 — Aceitar ou rejeitar diff

- **Descrição:** o usuário poderá aceitar ou rejeitar cada alteração proposta.
- **Prioridade:** Must
- **Origem:** refatoração.
- **Aceite:** aceitar aplica somente o trecho aprovado; rejeitar não altera o workspace.

### RF020 — Executar testes autorizados

- **Descrição:** testes existentes poderão ser executados somente após autorização.
- **Prioridade:** Must
- **Origem:** refatoração e testes.
- **Aceite:** comando e diretório são exibidos; a execução ocorre somente após confirmação.

### RF021 — Análise offline parcial

- **Descrição:** análises locais disponíveis deverão continuar quando backend ou IA estiverem indisponíveis.
- **Prioridade:** Should
- **Origem:** arquitetura híbrida.
- **Aceite:** o sistema informa a capacidade disponível e não representa uma resposta remota como disponível.

### RF022 — Bloquear transmissão sensível

- **Descrição:** o sistema deverá impedir ou exigir confirmação reforçada para conteúdo sensível identificado.
- **Prioridade:** Must
- **Origem:** privacidade.
- **Aceite:** `.env`, credenciais, chaves e diretórios de dependências não são enviados automaticamente.

### RF023 — Prévia antes de envio externo

- **Descrição:** o usuário deverá visualizar o conteúdo exato antes de cada envio externo.
- **Prioridade:** Must
- **Origem:** privacidade.
- **Aceite:** o envio não ocorre sem aprovação explícita de cada sessão ou projeto.

### RF024 — Revogar autorização externa

- **Descrição:** o usuário poderá revogar o consentimento de envio externo.
- **Prioridade:** Must
- **Origem:** privacidade.
- **Aceite:** depois da revogação, novas transmissões são bloqueadas até nova autorização.

### RF025 — Histórico local aplicável

- **Descrição:** o sistema poderá manter histórico local apenas na forma aplicada pelo MVP.
- **Prioridade:** Could
- **Origem:** privacidade e limite de persistência.
- **Aceite:** nenhuma memória persistente entre sessões é criada.

## D. Requisitos não funcionais

| ID | Nome | Requisito | Métrica ou pendência |
|---|---|---|---|
| RNF001 | Privacidade | Dados sensíveis não serão incluídos em transmissões automáticas. | Métrica por suíte de casos de proteção; limite a definir. |
| RNF002 | Segurança | Comunicações externas deverão usar mecanismo seguro definido na arquitetura. | Algoritmo e protocolo pendentes. |
| RNF003 | Autorização | Operações sensíveis exigirão confirmação explícita. | Cobertura por testes de cada operação. |
| RNF004 | Desacoplamento de IA | Núcleo não dependerá diretamente de SDK específico. | Verificável por dependências e interfaces. |
| RNF005 | Portabilidade | Backend poderá ser executado localmente ou em servidor próprio. | A estratégia de instalação será definida. |
| RNF006 | Extensibilidade | O núcleo deverá permitir novos provedores sem mudança direta no núcleo pedagógico. | Critério arquitetural a validar. |
| RNF007 | Eficiência | O sistema deverá evitar varreduras e novas análises desnecessárias. | Limites de latência e repetição pendentes. |
| RNF008 | Usabilidade | Interfaces e notificações deverão ser discretas e controláveis. | Critério de usabilidade a validar. |
| RNF009 | Confiabilidade | A indisponibilidade remota não deverá quebrar o estado local conhecido. | Cenários de falha a validar. |
| RNF010 | Disponibilidade offline parcial | Capacidades locais documentadas deverão continuar disponíveis. | Lista efetiva de capacidades a definir. |
| RNF011 | Manutenibilidade | Requisitos e decisões terão IDs estáveis e rastreabilidade. | Acompanhar matriz deste documento. |
| RNF012 | Rastreabilidade | Respostas e achados deverão indicar origem disponível no contexto. | Formato de evidência pendente na arquitetura. |

## E. Regras de negócio

| ID | Regra |
|---|---|
| RN001 | Nenhuma alteração de código é aplicada sem autorização. |
| RN002 | Nenhum comando ou teste é executado sem mostrar comando e diretório e receber autorização. |
| RN003 | O cadastro não é concluído sem confirmação do desenvolvedor. |
| RN004 | O workspace começa não autorizado; novas leituras dependem da autorização vigente. |
| RN005 | Código só é transmitido externamente após prévia e autorização por sessão ou projeto. |
| RN006 | Revogar a autorização externa bloqueia novos envios externos. |
| RN007 | Arquivos sensíveis não são transmitidos automaticamente. |
| RN008 | O modo consultivo não aplica alterações. |
| RN009 | O modo assistido apresenta exemplos ou soluções parciais, não alterações automáticas. |
| RN010 | A refatoração assistida prepara diffs para aceitar ou rejeitar. |
| RN011 | Um diff rejeitado não altera o workspace. |
| RN012 | Testes são evidência de preservação comportamental, não garantia absoluta. |
| RN013 | A análise automática ocorre somente para eventos habilitados. |
| RN014 | Respostas repetidas devem ser evitadas quando não houver mudança relevante. |
| RN015 | Indisponibilidade da IA não elimina capacidades locais efetivamente implementadas. |
| RN016 | Não existe memória persistente entre sessões no MVP. |

## F. Casos de uso e fluxos

### UC001 — Identificação e cadastro

1. O usuário abre o workspace.
2. A extensão identifica o projeto.
3. O sistema apresenta identificação e solicita cadastro.
4. O usuário confirma ou cancela.
5. Após confirmação, o projeto fica elegível para autorizações.

### UC002 — Autorização de acesso

1. O usuário solicita análise.
2. A extensão apresenta conteúdo e caminhos aplicáveis.
3. O usuário autoriza ou nega o acesso.
4. A revogação desativa novos acessos e envios.

### UC003 — Configuração do backend

1. O usuário informa o endereço.
2. A extensão valida o formato disponível.
3. O estado de conectividade é apresentado.
4. Falhas usam a capacidade local declarada ou informam indisponibilidade.

### UC004 — Configuração da IA

1. O usuário seleciona provedor e fornece sua chave.
2. A chave é armazenada conforme a solução segura definida na arquitetura.
3. O núcleo é isolado da implementação específica.
4. O usuário pode revogar ou substituir a configuração.

### UC005 — Análise manual

1. O usuário seleciona o arquivo Java.
2. A extensão apresenta o contexto enviado ou analisado.
3. O usuário autoriza análise externa quando necessário.
4. O sistema devolve achados, boas práticas e alternativas.

### UC006 — Análise automática

1. O usuário habilita eventos.
2. Um evento autorizado ocorre.
3. O sistema verifica relevância e redundância.
4. Uma análise ou notificação discreta é apresentada.

### UC007 — Consulta contextual

1. O usuário solicita contexto adicional.
2. A extensão identifica documentos ou referências relacionadas necessárias.
3. O usuário revisa o contexto exato.
4. A análise usa o contexto temporário autorizado.

### UC008 — Explicação pedagógica

1. O usuário solicita ou recebe uma explicação.
2. O sistema usa o modo e nível configurados.
3. Evidências, conceitos e trade-offs são apresentados.
4. O usuário pode aprofundar ou solicitar alternativas.

### UC009 — Refatoração

1. O usuário solicita refatoração.
2. O sistema apresenta alternativas e impacto.
3. A alteração é preparada como diff.
4. Nenhum arquivo é modificado nessa etapa.

### UC010 — Revisão de diff

1. O sistema mostra o diff.
2. O usuário aceita ou rejeita.
3. Somente alterações aceitas são aplicadas.
4. O resultado pode ser validado por testes autorizados.

### UC011 — Testes

1. O sistema apresenta comando e diretório.
2. O usuário autoriza ou cancela.
3. A execução utiliza somente o comando aprovado.
4. O resultado é apresentado como evidência limitada.

### UC012 — Indisponibilidade remota

1. O sistema detecta falha no backend ou provedor.
2. Uma análise local, se disponível, é oferecida.
3. Nenhuma resposta remota é simulada.
4. O usuário é informado da limitação.

## G. Critérios de aceitação

- **CA001 — Cadastro:** Dado um workspace aberto, Quando o usuário cancelar o cadastro, Então não haverá análise nem transmissão.
- **CA002 — Acesso:** Dado um workspace sem autorização, Quando o usuário solicitar análise, Então o sistema solicitará autorização antes da leitura ou transmissão.
- **CA003 — Arquivo aberto:** Dado um arquivo Java aberto, Quando o usuário solicitar análise manual, Então o arquivo será o contexto principal.
- **CA004 — Consulta ampliada:** Dada uma necessidade de referência externa ao arquivo, Quando a extensão indicar um arquivo relacionado, Então o usuário poderá revisar a inclusão.
- **CA005 — Documento:** Dado um documento selecionado, Quando a sessão terminar, Então o contexto não deverá ser reutilizado como memória persistente.
- **CA006 — Evento:** Dado um evento não habilitado, Quando ocorrer no workspace, Então nenhuma análise automática será iniciada.
- **CA007 — Redundância:** Dada uma alteração relevante já analisada, Quando não houver mudança no contexto elegível, Então uma nova análise não deverá ser iniciada automaticamente.
- **CA008 — Achados:** Dada uma recomendação, Quando ela for apresentada, Então deverá indicar evidência ou origem disponível e distinguir fato de opinião.
- **CA009 — Refatoração:** Dado um diff proposto, Quando o usuário rejeitá-lo, Então o workspace permanecerá sem alteração.
- **CA010 — Aplicação:** Dado um diff aprovado, Quando o usuário aceitar, Então somente os trechos aprovados serão aplicados.
- **CA011 — Testes:** Dado um comando de teste, Quando o usuário não autorizar, Então o comando não será executado.
- **CA012 — Envio externo:** Dado conteúdo elegível para serviço externo, Quando não houver autorização vigente, Então o conteúdo não será transmitido.
- **CA013 — Arquivo sensível:** Dado um `.env`, credencial, chave ou diretório de dependências, Quando uma análise externa estiver disponível, Então o conteúdo protegido não será enviado automaticamente.
- **CA014 — Revogação:** Dada uma autorização previamente concedida, Quando o usuário a revogar, Então novas leituras ou transmissões cobertas serão bloqueadas.
- **CA015 — Offline:** Dada a indisponibilidade do backend ou IA, Quando uma análise local implementada estiver disponível, Então o sistema informará essa capacidade e não fingirá processamento remoto.

## H. Limitações e pendências

### Pendências humanas

- confirmar o modo padrão de assistência;
- definir limites quantitativos de desempenho, latência e consumo;
- definir quais informações do histórico local podem ser armazenadas, sem persistência entre sessões;
- validar a lista efetiva de ferramentas Java;
- validar quais capacidades locais continuam disponíveis sem backend ou IA.

### Pendências técnicas

- framework do backend;
- banco de dados, caso necessário;
- protocolo de comunicação;
- mecanismo de autenticação;
- armazenamento seguro de credenciais;
- mecanismo de implantação;
- formato de diffs;
- ferramentas Java definitivas;
- limites de monitoramento periódico;
- formato de evidência das respostas.

Não devem ser considerados fatos nestas pendências: Python/FastAPI, TypeScript/Node.js, Spring Boot no backend, MariaDB, REST, Docker/Podman, Debian, Tailscale ou versões específicas.

## I. Matriz de rastreabilidade

| Decisão ou fonte | Requisitos relacionados | Regras | Critérios |
|---|---|---|---|
| Projeto identificado e confirmado | RF001–RF003 | RN003–RN004 | CA001–CA002 |
| Foco no arquivo aberto | RF004–RF006 | RN004 | CA003–CA005 |
| Assistência adaptativa | RF009–RF010, RF14–RF17 | RN008–RN010 | CA008 |
| Eventos configuráveis | RF012–RF013 | RN013–RN014 | CA006–CA007 |
| Privacidade | RF022–RF024 | RN005–RN007 | CA012–CA014 |
| Refatoração e testes | RF018–RF020 | RN001–RN002, RN011–RN012 | CA009–CA011 |
| Disponibilidade offline | RF021 | RN015 | CA015 |
