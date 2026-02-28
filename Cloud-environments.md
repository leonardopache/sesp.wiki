## [Home](Home)
## [Cloud](Cloud)

> [!NOTE] short description and summary 
> - [ ] [LabelOne](#linkone)
> - [ ] [Useful information](#commands)

### <ins>LinkOne</ins>  
________
##### #linkone

Cloud computer:
 uma camada conceitual de software e hardware no formato de serviços que disponibiliza uma abstraçao da infraestrutura fisica dos data centers espalhados pelo planeta. 

|On Premises | On Cloud|
|-|-|
|Hardware and software managed by the company |All the infrastructure on cloud|
|Server, DB, Firewall, etc |Servers and DB used on demand|
|Planning for capacity and usage |infrastructure shared with multiples clients|
|High cost and resources idle |Can be Saas PaaS or IaaS|
|Physical limitation for expansion ||

Principais caracteristicas da Nuvem
- Alta disponibilidade:
- Escalabilidade:
	- Vertical: Capacidade computacional pode ser aumentada em uma maquina virtual
	- Horizontal: Capacidade computacional pode ser aumentada incrementando o numero de replicas das maquinas virtuais
- Agrupamento de recursos
- Elasticidade
- Agilidade
- Distribuicao Geografica
- Recuperacao de desastres

Tipos de nuvens: 
Privada: 
- Um unico usuario
- Uma nuvem privada é, em geral, construída sobre um data center privado ou em infraestrutura não compartilhada com outras empresas
Publica:
- Multiplos usuarios utilizando a mesma infraestrutura
- Multiplas aplicacoes sendo executadas na mesma nuvem permanece transparente para ambos, prestadores e usuarios
- Cloud providers adquirem os servidores e dividem entre os clientes
Hibrida:
- É uma composição dos modelos de nuvens públicas e privadas
- Elas permitem que uma nuvem privada possa ter seus recursos ampliados a partir de uma reserva de recursos em uma nuvem pública
- Mantem os niveis de servicos mesmo que haja flutuacao rapida das necessidades dos recursos

Modelos de Servicos:

- Software como serviço (SaaS) 
	- Aplicacao (Data and Application)
	- Sistema Operacional (OS, Middleware, Runtime)
	- Computacao: (Maquinas Virtuais, Processamento)
	- Armazenamento: (Hard Disc, Backup)
	- Rede: (VPC, Load Balancer, Firewall, DNS)
- Plataforma como serviço (PaaS) 
	- Sistema Operacional (OS, Middleware, Runtime)
	- Computacao: (Maquinas Virtuais, Processamento)
	- Armazenamento: (Hard Disc, Backup)
	- Rede: (VPC, Load Balancer, Firewall, DNS)
- Infraestrutura como serviço (IaaS)
	- Computacao: (Maquinas Virtuais, Processamento)
	- Armazenamento: (Hard Disc, Backup)
	- Rede: (VPC, Load Balancer, Firewall, DNS)
![[Pasted image 20240329222300.png]]
Comum em todos os Modelos de Servicos
###### Rede  
Provê conectividade, endereçamento e segurança  
• Tanto entre máquinas virtuais, discos e com sistemas on Premises
	**Rede Virtual**
	• Endereçamento IP
	• Isolamento
	• Endereçamento estático e dinâmico
	**DNS**
	• Atribuição de IPs para nomes de domínio
	• Designação de DNS para servidores
	**CDN**
	• Distribuição geográfica de conteúdo
	• Diminuição da latência para usuários globais
	**VPN**
	• Comunicação privada e segura entre servidores locais e na nuvem
	**Balanceamento de Carga**
	• Distribuição do tráfego entre servidores
	**Gateway e Firewall**
	• Proteção contra DDoS • Aplicação de políticas de conectividade
###### Armazenamento  
- Armazenamento de Discos (**blocos**)  
- Armazenamento Blob, dados não estruturados (**objetos**)
- Armazenamento de **Arquivos** e Backup  (**arquivos**)
###### Computação  
Máquinas Virtuais:
	**Propósito Geral**  
	• Servidores de teste e desenvolvimento  
	• Servidores Web  
	• Relação equilibrada entre CPU-Memória.
	**Otimizada para Processamento**
	• Servidores de tráfego médio
	• Servidores de aplicativos
	• Alta relação CPU-Memória
	**Otimizada para Memória**
	• Servidores de banco de dados relacionais
	• Servidores de cache
	• Alta relação de memória-núcleo
	**Otimizada para Armazenamento**
	• Alta taxa de transferência de entrada/saída
	• Ideal para big data, SQL e noSQL
	**GPU**
	• Grid de Placas Gráficas
	• Otimizado para renderização de video
	**Alto Desempenho**
	• Grande quantidade de CPUS
	• Placas de Rede de alto desempenho

Regiões e Zonas de Disponibilidade:
Áreas geográficas com um conjunto de datacenters conectados por uma rede de cabos transcontinentais
- Zonas de disponibilidade:
	- Um ou mais datacenter dentro de uma regiao geografica
	- Redundancia de energia e rede
	- DIstanciamento entre os datacenters definidos para suportar catastrofes
	- baixa latencia entre comunicacao entre as zonas
- Regioes: 
	- Dentro de uma região pode existir mais de uma zona de disponibilidade para prover redundância e alta disponibilidade
	- Atendem à critérios regulatórios, como armazenamento de dados em determinados países mas também à questões como replicação de dados e baixa latência
- Instancias:
	- É recurso disponibilizado na nuvem, como uma máquina virtual
	- Cada máquina virtual provisionada na rede possui um endereço IP interno
	- Uma instância pode ser alocada em uma zona de disponibilidade de uma região

Regiões Especiais: 
Atendem a critérios de compliance e requisitos legais de governos 
- Azure Government
- AWS GovCloud
- AWS China

Openstack Project [link](https://www.openstack.org/)
- Projeto da Nasa e Rackspace Hosting, iniciado em 2010

Xen Project – Linux Foundation [link](https://xenproject.org/)
- Aplicação Open Source para construção de ambientes virtualizados
