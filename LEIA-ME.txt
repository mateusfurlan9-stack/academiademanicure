ACADEMIA DA MANICURE — VS CODE
Extraia o ZIP e abra a pasta academia-da-manicure no VS Code.
Com Node.js instalado, abra o terminal e execute:
npm install
npm run dev

Para gerar a versão de publicação:
npm run build

A saída fica em dist. Essa pasta já contém a versão pronta.
Para obter um link público, publique o projeto em uma hospedagem.
Na Vercel: Vite; comando npm run build; pasta de saída dist.
O arquivo vercel.json está incluído.
Não envie node_modules ao GitHub.

EDIÇÃO
src/App.vue: páginas e navegação.
src/components: conteúdo dos cursos.
src/config/siteConfig.js: dados e contatos.
src/style.css: aparência.
public/media: imagens.
