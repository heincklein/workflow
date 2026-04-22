nam: fluxo de lancamento 

on: aplicação de avaliação:
  push: commit
    bbranches: [ main ]

jobs :
  gestao_academica:
    runs-on: ubuntu-latest
    steps:
      - name: 1. levanta
        run: echo "me levanto da cama."

      - name: 2. banheiro
        run: echo "vou ao banheiro."

      - name: 3. cozinha
        run: echo "vou ao cozinha."

      - name: 4. cozinhar
        run: echo "preparo minha comida."

      - name: 5. comer
        run: echo "como minha comida."
