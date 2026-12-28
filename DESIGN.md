# Identidade Rodovia

Marca v2: azul de placa #1553A6, verde do app #00764B, asfalto #1E2124, Overpass local. Avatares sem borda. Ícone da aba (`favicon.*`, `favicon-16/32.png`) com cantos arredondados, na mesma proporção do ícone do cabeçalho; `logo-*.png` e `maskable-*` ficam quadrados, porque o celular arredonda sozinho.

- `index.html` + `styles.css`: página única, um aparelho com abas das telas e a tabela Grátis × Pro. Botões no azul da marca; verde em "Veja no balão." (o azul ficou apagado no asfalto), na aba ativa, nas telas do app e nos sinais de "sim". Textos falam em "corrida" (a Política e os Termos mantêm "oferta"). Pouco texto, sem promessas e sem citar ou mostrar marcas de apps de terceiros.
- Convite do teste (`#testar`): faixa azul depois do topo com 3 passos (grupo Google, aceitar o teste, instalar). Enquanto o app não abre para todos, "Testar" e "Quero testar grátis" levam a ela, porque o link da loja dá 404 para quem está fora do teste. Quando abrir: tirar a faixa, devolver a linha tracejada (`lane-dash`) e apontar os botões para a Google Play com "Baixar". Prévias em `../redesign-giramais/convite-site/`.
- `privacy/` e `termos/` + `assets/doc.css`: documentos simples, sem decoração.
- Pro, nomes oficiais: Leituras sem limite, Sem anúncios, Histórico, Cálculo de lucratividade, Balão customizável, Câmera veicular.

`assets/screens/`: capturas do app com dados de demonstração; não retocar a interface do Gira Mais. `oferta-balao.webp` é uma captura real de oferta com dados fictícios e marcas removidas, com o balão real por cima. Nela e em `historico.webp`, só o vocabulário foi trocado ("Corrida", "de corrida") por `../marketing/instagram/fonte/telas.py`. `lucratividade.webp` é uma captura do Galaxy A55 em 2026-12-26 (app no commit 4e204c6); só a faixa do relógio veio da captura anterior, para não mostrar notificações. Fontes e propostas em `../redesign-giramais/site-novo/`.
