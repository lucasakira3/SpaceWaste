# Space Waste

Sistema para planejar a coleta de lixo espacial: acompanha detritos em órbita, calcula a ordem de coleta e controla a frota de naves. Projeto acadêmico da Global Solution 2026/1 da FIAP, com o tema Economia Espacial.

[Abrir a versão web](https://space-waste.vercel.app)

![Página inicial do Space Waste](docs/tela.webp)

## O projeto

São duas partes independentes:

- **`java/`**: aplicação de console com o cadastro de detritos, naves e estações e o cálculo de rotas
- **`web/`**: interface em React com dados simulados

### Cálculo da rota

A ordem de coleta usa a heurística do vizinho mais próximo. A diferença de altitude tem peso dobrado na distância, porque mudar de altitude gasta mais combustível do que se deslocar na mesma órbita.

### Interface web

- Globo 3D desenhado em Canvas, com naves e detritos clicáveis
- Seleção de alvos e simulação da coleta
- Controle de carga com cálculo do centro de massa e balanceamento automático
- Cadastro de naves e tripulação ([guia da tela de frota](web/FLEET_MANAGER_README.md))
- Assistente de ajuda baseado em palavras-chave

## Tecnologias

Java, React, Vite e SQL. O modelo do banco está em `projeto(banco)/` e o diagrama de classes em `uml/`.

## Como executar

**Console** (JDK 11 ou superior, no Windows):

```cmd
cd java
javac -encoding UTF-8 -d out -sourcepath src src\br\com\spacewaste\Main.java
java -cp out br.com.spacewaste.Main
```

**Web** (Node.js):

```bash
cd web
npm install
npm run dev
```

## Equipe

Code Crew 2026, Engenharia de Software, FIAP.
