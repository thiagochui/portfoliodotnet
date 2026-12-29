# PortfolioDotNet — Thiago Chui

Portfólio profissional criado com C# e Blazor WebAssembly (.NET 10), com publicação como site estático para hospedagem compartilhada.

## Importante: como gerar o ZIP publicável sem instalar nada no seu computador

Este pacote contém o código-fonte Blazor. O ZIP final da HostGator precisa ser compilado pelo .NET SDK. Para isso, foi incluído um workflow do GitHub Actions que faz a compilação na nuvem.

### Passos

1. Entre em https://github.com e crie um repositório vazio chamado `PortfolioDotNet`.
2. No navegador, use **Add file → Upload files** e envie os arquivos e pastas deste pacote (incluindo `.github`).
3. Faça o commit na branch `main`.
4. Abra a aba **Actions** do repositório. Se solicitado, habilite GitHub Actions.
5. Selecione **Build Blazor portfolio for HostGator** e clique em **Run workflow**.
6. Quando o workflow terminar com sucesso, abra a execução e baixe o artefato `PortfolioDotNet-HostGator`.
7. O arquivo baixado será `PortfolioDotNet-HostGator.zip`. Extraia seu conteúdo e envie os arquivos e pastas extraídos para `public_html` na HostGator.

## Atenção à URL/base path

O arquivo `wwwroot/index.html` usa `<base href="/" />`, apropriado quando o site fica na raiz do domínio (por exemplo, `https://seudominio.com.br/`). Se for instalar em uma subpasta, o base href precisa corresponder ao caminho da subpasta e a aplicação deve ser recompilada.

## Personalização

- Conteúdo e seções: `Pages/Home.razor`
- Aparência: `wwwroot/css/app.css`
- Título, fontes e metadados: `wwwroot/index.html`
- Comportamento do menu: código C# no final de `Pages/Home.razor`

## Conteúdo demonstrativo

Os cards de projeto são mockups ilustrativos e estão identificados como demonstrativos. Troque-os por imagens e links de projetos reais antes de apresentar como trabalhos concluídos.

## Requisitos de hospedagem

A hospedagem deve servir arquivos estáticos e permitir `.htaccess`/mod_rewrite para fallback de rotas. Não é necessário suporte a ASP.NET no servidor, porque o runtime Blazor WebAssembly é entregue ao navegador.
