# Desktop ou notebook?

Comparativo interativo de custo-benefício entre um notebook gamer (Lenovo LOQ e similares, RTX 4050) e um desktop montado (Ryzen 5 5600 + RTX 5060), os dois com memória DDR4 para a comparação ser justa.

**Abrir no celular ou no computador:** https://rubensparaiso.github.io/desktop-vs-notebook/

A página funciona direto no navegador do celular, sem instalar nada.

## O que dá para fazer na página

- **Trocar de cenário** no topo: *Mais barato* (cada opção no seu preço mínimo) ou *Mesmo orçamento* (os dois setups com teto de ~R$ 7.750).
- No cenário *Mais barato*, comparar o desktop com o **notebook sozinho** ou com o **notebook + monitor, teclado e mouse**.
- Ver a **régua de preço**, que mostra onde cada opção cai entre R$ 5 mil e R$ 8 mil e quanto é a diferença.
- Ler a **ficha técnica** lado a lado; o fundo colorido marca quem vence em cada item.
- Girar a **bancada 3D** com o dedo para ver o espaço que cada setup ocupa na mesa.
- Tocar nos critérios do **gráfico radar** para ver o que cada um mede.
- **Compartilhar este cenário**: no celular abre o compartilhamento do sistema (WhatsApp etc.); no computador copia o link.

### Links diretos para cada cenário

| Cenário | Link |
|---|---|
| Mais barato, notebook sozinho | [abrir](https://rubensparaiso.github.io/desktop-vs-notebook/?cenario=1&modo=aio) |
| Mais barato, notebook + periféricos | [abrir](https://rubensparaiso.github.io/desktop-vs-notebook/?cenario=1&modo=peripherals) |
| Mesmo orçamento (~R$ 7.750) | [abrir](https://rubensparaiso.github.io/desktop-vs-notebook/?cenario=2) |

## Resumo dos números

| | Notebook | Desktop | Diferença |
|---|---|---|---|
| Mais barato (notebook sozinho) | R$ 5.611 | R$ 7.250 | +R$ 1.639 |
| Mais barato (notebook + periféricos) | R$ 6.661 | R$ 7.250 | +R$ 589 (+8,8%) |
| Mesmo orçamento | R$ 7.349,99 | R$ 7.699,99 | +R$ 350 |

| Item | Notebook | Desktop |
|---|---|---|
| Placa de vídeo | RTX 4050 Laptop, 6 GB | RTX 5060 Desktop, 8 GB |
| Overwatch 2 (1080p High, estimado) | ~120 FPS | ~160 FPS |
| Nota de custo-benefício | 6,5 / 10 | 8,5 / 10 |
| Upgrade | Só RAM e SSD | CPU, GPU, RAM, fonte e gabinete |

**Veredito:** o desktop vence no custo-benefício real. O notebook só compensa se a portabilidade for essencial, e o tablet já cobre a universidade.

Preços levantados em dezembro de 2026; FPS e notas são estimativas para comparação, não medições.

## Rodar no computador

Baixe o `index.html` e abra no navegador. É um arquivo único: React 18, Tailwind CSS, Three.js r128 e Babel vêm de CDN, então precisa de internet, mas não tem instalação nem etapa de build.

## Publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em *Build and deployment*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em um ou dois minutos o endereço aparece no topo dessa mesma tela.

Se o nome do repositório ou do usuário mudar, atualize a constante `PUBLIC_URL` no `index.html`. Ela é o endereço usado pelo botão de compartilhar quando a página está aberta dentro de outro app (por exemplo, a pré-visualização do Claude), onde o endereço da própria página não serve para mandar a alguém.
