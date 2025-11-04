🧩 Desafio Técnico — Catálogo Interativo
🎬 Contexto

Você deverá desenvolver uma aplicação que permita aos usuários explorar um catálogo interativo de itens, com informações detalhadas e integração com mapa ou local de disponibilidade.

O tema é livre, podendo ser:

🎮 Jogos

🎥 Filmes

📺 Séries

🍥 Animes

O objetivo é que o usuário consiga visualizar uma lista de itens, acessar os detalhes de cada um e descobrir onde estão disponíveis — o que pode variar conforme o tema:

Tema	Exemplo de “locais disponíveis”
🎮 Jogos	Lojas físicas ou plataformas (Steam, PS Store, Xbox, etc.)
🎥 Filmes	Cinemas, streamings, locadoras
📺 Séries	Plataformas de streaming
🍥 Animes	Serviços de streaming ou eventos/animeshows

👉 Se o item estiver disponível em plataformas online (como Netflix ou Steam), o mapa pode ser substituído por links e informações contextuais.
👉 Se houver locais físicos (como cinemas, lojas, eventos), o sistema deve exibir um mapa interativo com a localização.

🎯 Objetivo

Criar uma aplicação composta por:

Frontend (React + TypeScript) — responsável pela interface do usuário.

API — responsável por fornecer os dados dos itens e dos locais disponíveis.

Banco de dados — armazenando os dados usados pela aplicação.

Você tem liberdade total para definir a arquitetura e as tecnologias do backend e banco.

⚙️ Requisitos

O frontend deve ser desenvolvido em React com TypeScript.

O backend e o banco de dados podem usar qualquer tecnologia.

Deve existir uma página inicial com a listagem dos itens.

Ao clicar em um item, deve ser exibida uma página de detalhes, contendo:

Informações sobre o item (nome, descrição, imagem, etc.);

Os locais ou plataformas onde está disponível;

Quando aplicável, um mapa interativo mostrando o local físico.

Deve existir uma área de identificação do projeto (nome ou logotipo).

Funcionalidades extras (cadastro, edição, etc.) são opcionais.

🗺️ Localização / Disponibilidade

A forma de exibir o “local” deve se adaptar ao tema escolhido:

Mapas físicos (quando fizer sentido):

Pode ser implementado com Leaflet + OpenStreetMap (sem chave de API)

Ou Google Maps API, se preferir.

Disponibilidade online (streamings, plataformas, etc.):

Exiba links clicáveis, ícones de serviços ou informações de acesso.

🚀 Deploy (Opcional, mas diferencial)

Você pode publicar o projeto em qualquer serviço gratuito:

Frontend: Vercel, Netlify, etc.

Backend: Render, Railway, Fly.io, etc.

Ou usar Docker para rodar localmente.

Inclua no README:

Onde o projeto está hospedado;

Como acessar (URLs e instruções).

🧪 Entregáveis

Código completo do frontend e backend;

Script ou instrução de criação/população do banco (se aplicável).

💡 Observações

Liberdade total de escolha de tema, tecnologias e arquitetura;

Avaliaremos qualidade de código, organização, clareza e criatividade;

O projeto deve rodar localmente ou estar disponível online;

Mostre seu estilo e raciocínio técnico!

Boa sorte e bom desenvolvimento 🚀
