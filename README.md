# 1. Inicializa o Git na sua pasta local
git init

# 2. Adiciona todos os seus arquivos para serem salvos
git add .

# 3. Cria o seu primeiro ponto de salvamento (Commit)
git commit -m "Primeiro commit: adicionando arquivos"

# 4. Define a branch principal como 'main'
git branch -M main

# 5. Conecta o seu terminal ao repositório do GitHub (cole a URL que você copiou)
git remote add origin https://github.com/seu-usuario/meu-primeiro-projeto.git

# 6. Envia os arquivos para o GitHub
git push -u origin main
