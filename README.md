# meu-projeto-wiremock
🤖 API Mock de Eletrônicos com WireMock Standalone
Este projeto simula uma API de gerenciamento de produtos eletrônicos usando o WireMock Standalone. Ideal para testes de frontend, desenvolvimento paralelo e testes de performance.

📌 Pré-requisitos
Para executar este projeto, você precisa ter instalado:

Java Runtime Environment (JRE): Necessário para rodar o arquivo .jar do WireMock.

WireMock Standalone JAR: O arquivo wiremock-standalone-3.13.1.jar já está incluído neste repositório.

🚀 Como Executar a Simulação da API
Siga os passos abaixo para iniciar o servidor de simulação no seu ambiente local.

1. Clonar o Repositório
Baixe o projeto para sua máquina usando o Git:

Bash

git clone https://github.com/SimoneSS15/meu-projeto-wiremock.git
cd meu-projeto-wiremock
2. Iniciar o Servidor WireMock
Execute o arquivo JAR no terminal. Utilizamos a porta 8081 para evitar conflitos com outros serviços comuns.

Bash

java -jar wiremock-standalone-3.13.1.jar --port 8081
Atenção: Mantenha esta janela do terminal aberta enquanto estiver usando a API simulada.

3. Endpoints Disponíveis
Com o servidor rodando, a API estará acessível em http://localhost:8081.

Método	Endpoint	Descrição
GET	/api/eletronicos	Lista todos os eletrônicos configurados no stub.
POST	/api/eletronicos	Simula o cadastro de um novo produto (retorna 201 Created e um id fixo).

Exportar para as Planilhas
🛠️ Detalhes da Configuração (Stubs)
Os arquivos de configuração do WireMock estão localizados na pasta mappings/.

A pasta mappings/ define as regras de requisição e resposta.

A pasta __files/ armazena o corpo JSON de respostas mais longas, mantendo os stubs mais limpos e organizados.

Para simular novos cenários (erros, respostas diferentes), basta editar ou adicionar arquivos JSON na pasta mappings/.
