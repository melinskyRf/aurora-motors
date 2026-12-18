# Aurora Motors

Catálogo de carros de luxo com galerias, fichas individuais e formulário de interesse.

[Visitar a Aurora Motors](https://aurora-motors-premium-build.vercel.app)

## Como explorar

Escolha um carro em destaque, abra `/carro/:id` e compare a ficha com a galeria. O site também apresenta opções de financiamento.

## Desenvolvimento local

O projeto usa React, TypeScript e Vite. Use Node.js 22.13+ e npm. Na raiz do repositório, execute

```sh
npm ci --legacy-peer-deps
```

Inicie com `npm run dev` e abra o endereço indicado pelo terminal.

## Onde alterar

- [Estrutura da aplicação](src/App.tsx)
- [`src/data/cars.ts`](src/data/cars.ts)
- [Dependências e comandos](package.json)

Para incluir um modelo, cadastre um identificador único e confira as imagens na página de detalhes. Valide o destino dos contatos antes de anunciar o veículo.

## Validação e publicação

Use `npm test` para rodar a suíte local. Use `npm run lint` para verificar o código. Gere a versão de produção com `npm run build`. Publique o conteúdo de `dist/`. Configure o servidor para devolver `index.html` ao abrir uma rota do aplicativo diretamente.
