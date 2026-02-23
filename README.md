# TemQuemFaça - App

Plataforma mobile-first regional para conectar prestadores de serviços rápidos (eletricistas, encanadores, pedreiros) a clientes, com interface baseada em redes sociais.

## Stack Tecnológica
* **Front-end:** HTML5, CSS3, JavaScript 
* **Back-end / Banco de Dados:** Supabase 
* **Arquitetura:** BaaS (Backend as a Service) com RLS para segurança de dados.

## Identidade Visual e UI
* **Cores Principais:** Laranja Vibrante e Preto/Cinza Escuro (Textos e fundos).
* **Navegação:** Barra inferior fixa com 5 ações (Início, Explorar, Adicionar [+], Salvos, Perfil). O botão de adicionar possui destaque circular na cor laranja.
* **Componente Base (Feed):** Cards de postagem com Avatar do profissional, imagem do serviço (100% de largura), barra de ações (curtir, comentar, salvar) e descrição formatada.

## Estrutura do Banco de Dados (Supabase)
O projeto utiliza 5 tabelas principais com relacionamentos:
1. `users`: Dados de perfil e contato (WhatsApp) via Auth.
2. `posts`: Os serviços anunciados.
3. `comments`: Avaliações e mensagens públicas nos posts.
4. `likes`: Registro de curtidas.
5. `saved_posts`: Registro de itens favoritados pelos usuários.

*Nota: O fluxo de contato inicial redireciona o cliente para o WhatsApp do prestador (wa.me/...) utilizando o telefone cadastrado na tabela users.*
