# Desplegar de forma automática

1. Instalamos la librería de gh-pages con npm install gh-pages --save-dev
2. Añadimos al package.json los comandos para hacer la build en el entorno de desarrollo:
    "prebuild:dev": "npm run type-check",
    "build:dev": "vite build --mode development",
    "deploy": "gh-pages -d dist"
3. Ejecutamos npm run deploy para comprobar que se ejecuta bien en el entorno local.
4. A continuación realizamos un commit y un push en la rama main. Gracias a la librería gh-pages se creará automáticamente una rama gh-pages con la carpeta dist. Esto se lo estamos indicando en el package.json con "deploy": "gh-pages -d dist".

## Deploy de forma automática cada vez que se mergee a main.

Para hacer que el deploy se realice de forma automática debemos:
1. Crear un archivo .yml en la carpeta .github --> workflows. En este caso le he puesto cd.yml de nombre al archivo, pero puede ser el nombre que veamos oportuno. Le he añadido la configuración correspondiente:
on:
  push:
    branches:
      - main
Esta sección hace que cada vez que se mergee o se suba main se realice el despliegue.

cd:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v6

      -name: Use SSH key
      run: |
        mkdir -p ~/.ssh
        echo "${{secrets.SSH_PRIVATE_KEY}}" > ~/.ssh/id_rsa
        sudo chmod 600 ~/.ssh/id_rsa

      - name: Git config
        run: |
          git config --global user.email "cd-user@my-app.com"
          git config --global user.name "cd-user"

      - name: Install
        run: npm ci

      - name: Build
        run: npm run build

      - name: Deploy
        run: npm run deploy -- -r git@github.com:GuilleFerres/meal-planner-automation-deploy.git

Con la sección de cd le decimos en qué máquina queremos realizar el despliegue, en este caso nos interesa una máquina de ubuntu-latest. En "steps" le añadimos los pasos que ha de seguir para realizar el despliegue. 


