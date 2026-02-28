## [Home](Home)
## [System Design](System-Design)

Message Digest: Hash function - algorithm that produce a fixed size sequence not revertible of characters based on the input text. 
- Message Digest Algorithm (MD5)  
	- Resumo de mensagem de 128bits  
	- Documentação RFC-1321  
- SHA-1
	- Resumo de mensagem de 160bits  
	- Padrão no EUA

Codificação Base64

Autenticação HTTP – Basic

Autenticação HTTP – Digest (Cliente e servidor não trocam informações de senha, apenas o hash.)

Autenticação HTTP – Bearer  (Token Authentication)

JSON Web Token (JWT)  
Padrão que define uma forma compacta e segura de transferência de informações baseada em tokens no formato JSON (RFC-7519), utilizado em mecanismos de autenticação e autorização.

OAuth – Open Authorization
Framework aberto definido pelo IETF (RFC 6749) com foco na autenticação e autorização de recursos na Web

Características  
– Evita exposição de senhas  
– Baseado no uso de tokens e Autenticação Bearer  
– Facilita a interoperabilidade (Web, Mobile, Server)  
– Controla a validade e o escopo do acesso concedido

OAuth – Papéis
- **Dono do Recurso:** Entidade que possui recursos na rede e pode ser solicitado a autorizar o acesso a estes recursos protegidos.
- **Aplicação Cliente:** Aplicações utilizadas para acessar recursos na rede. Podem ser confidenciais ou públicos.
- **Servidor de Autorização:** Sistema que controla a geração de tokens de acesso para as aplicações cliente. Ex: Google Accounts
- **Servidor de Recursos:** Sistema que mantém recursos na Internet e pode fornece tais recursos por autorização do dono

OAuth – Tipos de Autorização
- **Código de Autorização (Authorization Code):** Aplicação Cliente é uma aplicação Web ou nativa e mantém uma chave secreta. Ex: Site X acessa seus dados no facebook
- **Autorização Implícita (Implicit Grant):** Aplicação Cliente é baseada no browser e não pode manter uma chave secreta. Ex: Aplicações SPA (Single Page Web)
- **Credenciais do Usuário (Resource Owner Password Credentials):** Aplicação Cliente é próxima do Servidor de Autorização e requer usuário e senha, normalmente, ambos feitos pela mesma empresa. Ex: Aplicativo "Gerenciador de Negócios" do facebook 
- **Credenciais do Cliente (Client Credentials)** Aplicação Cliente é a proprietária dos recursos e não o usuário final. Ex: Cloud Azure acessando dados em storage interno

OAuth – Refresh token

Cross-Origin Resource Sharing (CORS)
