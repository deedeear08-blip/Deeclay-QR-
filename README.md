Deeclay QR

QR Code Generation & Management Platform

"Python" (https://img.shields.io/badge/Python-Backend-blue?logo=python)
"FastAPI" (https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi)
"SQLite" (https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)
"Deeclay Tech" (https://img.shields.io/badge/Deeclay-Tech-black)

Sobre o projecto

Deeclay QR é uma aplicação web desenvolvida para simplificar a criação, organização e gestão de QR Codes, permitindo transformar diferentes tipos de informação em códigos digitais de acesso rápido.

O projecto nasceu da necessidade de disponibilizar uma ferramenta prática que facilite a partilha de informações entre pessoas, clientes e empresas, reduzindo a necessidade de introduzir manualmente endereços, contactos e outros dados.

A plataforma foi concebida para permitir a criação de QR Codes destinados a diferentes finalidades, como partilha de contactos, acesso a redes Wi-Fi, comunicação pelo WhatsApp, pagamentos e divulgação de links.

Com uma arquitectura baseada em Python, FastAPI e SQLite, o Deeclay QR procura oferecer uma solução leve, funcional e acessível, com potencial de utilização tanto pessoal como empresarial.

Problema que procura resolver

A partilha de informações através de métodos tradicionais pode ser pouco prática, especialmente em ambientes comerciais.

O Deeclay QR procura simplificar esse processo, permitindo que informações sejam convertidas em códigos QR que podem ser digitalizados através da câmara de um smartphone.

Objectivos

- Facilitar a criação de QR Codes.
- Simplificar a partilha de contactos e informações.
- Disponibilizar uma ferramenta útil para empresas e particulares.
- Organizar e gerir QR Codes.
- Desenvolver uma API para suportar as funcionalidades da aplicação.
- Proporcionar uma experiência simples e acessível.
- Criar uma solução digital com potencial de expansão.

Principais aplicações

1. QR Code para WhatsApp

Facilitar o acesso directo a contactos e conversas no WhatsApp.

2. QR Code para pagamentos

Permitir a partilha de informações ou referências de pagamento através de códigos QR, conforme o formato suportado.

3. QR Code para contactos

Facilitar a partilha de informações de contacto.

4. QR Code para Wi-Fi

Permitir a partilha de credenciais de acesso a redes sem fios através de QR Codes.

5. QR Code para links

Transformar endereços de páginas web em códigos QR de acesso rápido.

Público-alvo

O Deeclay QR destina-se a:

- Pequenos e médios negócios.
- Lojas e estabelecimentos comerciais.
- Restaurantes e prestadores de serviços.
- Empreendedores e profissionais independentes.
- Empresas que pretendem facilitar a partilha de informações.
- Utilizadores que procuram criar QR Codes de forma simples.

Tecnologias utilizadas

Tecnologia| Aplicação
Python| Lógica principal do backend
FastAPI| Desenvolvimento da API
SQLite| Armazenamento de dados
HTML| Estrutura da interface web
CSS| Estilização e apresentação
JavaScript| Interactividade da aplicação

Arquitectura

O projecto utiliza uma arquitectura web com separação entre a interface do utilizador e os serviços backend.

Fluxo de funcionamento:

Utilizador → Interface Web → API FastAPI → Base de Dados SQLite

A API é responsável por processar as operações da aplicação, enquanto a base de dados permite armazenar as informações necessárias à gestão do sistema.

Autenticação e gestão

A arquitectura do projecto contempla funcionalidades de autenticação e gestão de dados, permitindo desenvolver uma experiência organizada e preparada para diferentes utilizadores.

Instalação e execução

Pré-requisitos

- Python 3.10 ou superior.
- pip.
- Git.

1. Clonar o repositório

git clone https://github.com/deedeear08-blip/Deeclay_QR.git

2. Entrar na pasta

cd Deeclay_QR

3. Criar um ambiente virtual

python -m venv venv

4. Activar o ambiente virtual

Linux / Termux:

source venv/bin/activate

Windows:

venv\Scripts\activate

5. Instalar as dependências

pip install -r requirements.txt

6. Executar a API

O comando depende do ponto de entrada definido no projecto.

Exemplo, caso a aplicação esteja em "main.py":

uvicorn main:app --reload

A documentação interactiva da API pode ser disponibilizada através de:

http://127.0.0.1:8000/docs

Possibilidades de evolução

O Deeclay QR poderá evoluir com funcionalidades como:

- Painel de controlo para utilizadores.
- Histórico de QR Codes criados.
- Gestão de QR Codes por conta.
- Personalização visual dos códigos.
- Download em diferentes formatos.
- QR Codes dinâmicos.
- Estatísticas de digitalização.
- Planos gratuitos e premium.
- Ferramentas específicas para empresas.

Visão do projecto

O Deeclay QR pretende tornar a utilização de QR Codes mais simples, prática e acessível, oferecendo uma ferramenta que pode apoiar a comunicação, a divulgação e a digitalização de pequenos e médios negócios.

Autor

Pedro João 🇦🇴

Desenvolvimento de software, APIs, automação e soluções digitais.

GitHub: https://github.com/deedeear08-blip

---

Deeclay QR — Connecting Information Through QR Codes.
