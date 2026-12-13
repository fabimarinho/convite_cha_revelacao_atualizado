# Convite digital interativo - Chá Revelação

Convite digital em HTML para o chá revelação.

## Estrutura do projeto

```text
convite-cha-revelacao/
├── index.html
├── informacoes.html
├── assets/
│   ├── convite-cha-revelacao.png
│   ├── imagem-convite.png
│   └── outras-imagens/
└── README.md
```

## Arquivo principal

O `index.html` mostra somente a imagem do convite. A página separada `informacoes.html` não contém a imagem e reúne ícones clicáveis para confirmação de presença, opções de presente e localização.

## Como visualizar

1. Abra o arquivo `index.html`.
2. Clique duas vezes nele para abrir no navegador.
3. Também é possível arrastá-lo para a janela de um navegador.

Não é necessário instalar dependências ou executar um servidor para visualizar o convite.

## Como editar

1. Abra o projeto no VS Code.
2. Abra o arquivo `index.html`.
3. Edite o conteúdo diretamente no código HTML.
4. Salve o arquivo com `Ctrl+S`.
5. Atualize a página no navegador para conferir as mudanças.

## Recursos

- Convite em imagem PNG, sem QR codes ou ícones clicáveis.
- Página separada com ícones clicáveis para confirmação, opções de presente e localização.
- Confirmação de presença pelo WhatsApp e opções de presente na própria página.
- Link para o endereço no Google Maps.

## Publicação

Para publicar o convite em um site estático:

1. Mantenha `index.html`, `informacoes.html` e a pasta `assets` juntos na raiz do projeto.
2. Hospede essa pasta em um serviço de hospedagem estática, como GitHub Pages, Netlify ou Vercel.
3. Envie a imagem do convite e compartilhe separadamente o endereço público `/informacoes.html`.

Mantenha a pasta `assets` no mesmo nível do `index.html` para que a imagem do convite continue disponível.

O link é navegável localmente, mas só poderá ser aberto pelos convidados depois que o projeto estiver publicado e você compartilhar a URL pública gerada pelo serviço de hospedagem.
