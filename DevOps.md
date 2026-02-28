## [Home](Home)

Um abordagem baseada em capacidades técnicas, de processo e culturais que impulsionam uma maior entrega de software e  desempenho organizacional, melhorando a colaboração entre times de desenvolvimento, segurança, qualidade e infraestrutura.
##### Caminhos DevOps
- 1 permite fluxo rapido de trabalho da esquerda para direita, de desenvolvimento para Operaçoes para cliente.
- 2 permite um fluxo rapido e constante de feedback da direita para a esquerda em todos os estagios do fluxo de valor
- 3 possibilita a criaçao de uma cultura generativa de alta confiança que apoie uma abordagem dinamica, disciplinada e cientifica a experimentacao e tomada de rescos, facilitando a criaáo de aprendizado organizacional tanto de nossos sucessos como fracassos.

##### Capacidades Técnicas Básicas DevOps
- Prá$ca para gerir código fonte, arquivos de infraestrutura como código, para controle de versionamento, linhas de base e rastreabilidade.
- Automação de Testes  Prática para a execução  automatizada de testes  em diferentes níveis e  objetivos.
- Prática para construção  automatizada de  executáveis robustos  (builds).
- Prá$ca para a implantação  segura de executáveis em  ambientes de homologação e produção  (releases).
- Prática para executar  provisionar ativos de  infraestrutura e nuvens  através de código.
- Prática para virtualização  de ambientes, servidores  e software através de  contêineres leves.

##### Pipelines DevOps
Mecanismos automatizados  para reduzir o tempo de  entrega de demandas,  aumentar o feedback entre  pessoas e também habilitar  experimentos e inovações. As linhas de montagem  DevOps estão focadas em  automatizar e conectar  atividades realizadas por  várias equipes

Alguns tipos de pipeline:
- Pipeline de Integracao continua (CI)
- Pipeline de Entrega continua (CD)
- Pipeline de Segurancao de container

Alguns beneficios de pipelines:
- Reducao de tempo de execucao de tarefas
- Capacidade de definir fluxos de trabalhos 
- Automacao de infraestrutura de DevOps com containers
- Tramitacao de feedback e feedfoward

##### Automacao de Builds:
 Pratica essencial para garantir que os executaveis sejam gerados de forma consistente periodicamente. Pilar basico para fluxos de CI eh externalizar as dependencias (biblioteca e configuracoes) feitas na IDE para scripts que possa ser executados por robos. Atrelado com scripts de construcao de builds a execucao de um conjunto minimo de testes de unidade (smoke test) eh uma boa pratica para estabelecer uma confiabilidade minima ao executavel.
 
##### Automacao de Entregas:
 Buscar garantir que o processo de promoção do executável entre os ambientes sejam automatizados e assim tornados consistentes e eficientes gerando os beneficios de reducao do tempo de entrega, reducao de errors em implantacao devido a configuracao de parametros, maior harmonia entre os times envolvidos e maior confiabilidade e seguranca no processo.
 Obs. Automatizar a entrega de builds também deve considerar a promoção de scripts de banco de dados e o transporte de dados de configuração.

##### C. Deployment vs C. Delivery
 - Continuous Deployment: todas as estapas sao automatizadas 
```mermaid
stateDiagram
    direction LR
    [*] --> UnitTest 
    state Continuous-Deployment {
        UnitTest --> PlataformTest: Auto
        PlataformTest --> DeliveringToStaging: Auto
        DeliveringToStaging --> ApplicationAcceptanceTest: Auto
        ApplicationAcceptanceTest --> DeployProduction: Auto
        DeployProduction --> PostDeployTests: Auto
    }
    PostDeployTests --> [*]
```
- Continuous Delivery: a etapa de publicacao em producao requer uma aprovacao humana, requisito necessario para ITIL por exemplo.
```mermaid
stateDiagram
    direction LR
    [*] --> UnitTest 
    state Continuous-Delivery {
        UnitTest --> PlataformTest: Auto
        PlataformTest --> DeliveringToStaging: Auto
        DeliveringToStaging --> ApplicationAcceptanceTest: Auto
        ApplicationAcceptanceTest --> DeployProduction: Manual
        DeployProduction --> PostDeployTests: Auto
    }
    PostDeployTests --> [*]
```

##### Observabilidade:
tecnologias que permitem monitoração, registro (logging) e rastreamento permitem observar e analisar eventos diversos em ambientes  e software, banco de dados, infraestrutura, eventos de negócio. Tambem sendo incorporado ultimamente analise de tendencias, correlacao e capacidade de antecipacao de eventos.
Niveis de Observabilidade:
- Monitoring: coletar metricas para compreecao do comportamento da aplicacao e infraestructura;
- Logging: captura de mensagens que descrevem os eventos que estao acontecendo na aplicacao;
- Tracing: rastreamento do caminho percorrido por uma solicitacao dentro das diversos microservicos que compoe a aplicacao;

##### Containers
 método de virtualização em nı́vel de sistema operacional que permite executar uma aplicação e suas dependências como processos e com recursos isolados que simulam uma máquina virtual.

###### Docker:
Configuration in files:
- Dockerfile: is a text document that contains all the commands a user could call on the command line to assemble an image. [List of commands](https://docs.docker.com/reference/dockerfile/)
- docker-compose.yml: is a yml document that contains the definition to run multi-containers applications. [Overview](https://docs.docker.com/compose/) 

[Basic commands](https://docs.docker.com/reference/cli/docker/)
build (text files): `docker build [OPTIONS] PATH | URL | -   .`
run: `docker container run [OPTIONS] IMAGE [COMMAND] [ARG...]`
images: `docker images`
containers: `docker ps`
cleanup: 
- remove stoped containers `docker container prune [OPTIONS]` 
- remove a container `docker rm`
###### K8t:

Orquestradores de contêineres:
- Docker Swarm
- Kubernetes
- Mini-Kube/Open Shift

Infraestrutura como Código (**IaC**):  Abordagem na área de DevOps e gerenciamento de infraestrutura que trata a infraestrutura de computação como código de software.
1. **Automação**: Automatizar a criação e gerenciamento da infraestrutura. 
2. **Controle de Versão:** Tratar os arquivos de infraestrutura como código-fonte versionado.
3. **Declarativo:** Descrever o que se deseja na infraestrutura, não como alcançá-lo. 
4. **Provisionamento e Configuração:** Incluir o provisionamento e a configuração dos recursos. 
5. **Consistência e Conformidade:** Garantir consistência e conformidade entre ambientes. 
6. **Testes e Validação:** Realizar testes automatizados para validar os arquivos de infraestrutura.

##### Principle of chaos [link](http://principleofchaos.org)
> *Identificar as fragilidades antes que elas se manifestem em comportamentos aberrantes em todo o sistema. Lidar com as fraquezas mais significativas de forma proativa antes que afete os clientes em producao, gerenciar o caos inerente a esses sistemas, aproveitar o aumento da flexibilidade e velocidade e ter confianca nas implatacoes de producao, apesar da complexidade que representam.*

Processo de engenharia do caos (netflix chaosmonkey):
1. Comece definindo o "estado estável" como uma saída mensurável de um sistema que indica um comportamento normal.
2. A hipótese de que este estado estável continuará tanto no grupo controle quanto no grupo experimental.
3. Introduza variáveis que refletem eventos do mundo real, como servidores que falham, discos rígidos que funcionam mal, conexões de rede que são cortadas, etc.
4. Tente refutar a hipótese procurando uma diferença de estado estável entre o grupo controle e o grupo experimental.

##### Capacidades de Processos em DevOps
- Feedback do cliente
- Monitoramento dos sistemas para informar decisoes de negocio
- Notificacao proativa de falhas
- Simplificacao da aprovacao de mudancas
- Experimentacao em equipes
- Visibilidade do trabalho no fluxo de valor
- Gestao visual
- Limite de trabalho em processo (WIP)
- Trabalhando em pequenos lotes

##### Capacidades Culturais em DevOps
- Cultura organizacional generativa
- Satisfacao no trabalho
- Cultura de aprendizado
- Lideranca transformacional

##### Metricas DORA DevOps
1. Tempo de Entrega para Mudanças (Lead Time for Changes)
2. Frequência de Implantação (Deployment Frequency)
3. Tempo Médio para Recuperação (Mean Time to Recovery,  MTTR)
4. Taxa de Falha de Mudanças (Change Failure Rate)

##### Escala de Maturidade DevOps
1. Inicial:
2. Consciente
3. Gerenciado
4. Quantitativamente Gerenciado
