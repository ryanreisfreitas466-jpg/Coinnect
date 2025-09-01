echo "# Coinnect" > README.md
echo "node_modules/\n.env\nbuild/" > .gitignore
# Para LICENSE, crie um arquivo com o texto da licença que desejar

git init
git add README.md .gitignore LICENSE
git commit -m "Adicionar arquivos iniciais"
git remote add origin https://github.com/ryanreisfreitas466-jpg/Coinnect.git
git branch -M main
git push -u origin main
