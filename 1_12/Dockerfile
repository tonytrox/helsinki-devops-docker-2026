FROM ubuntu

WORKDIR /usr/src/app

RUN apt update && apt install -y curl

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
# 1. curl obtiene el contenido del script.
# 2. | redirige ese contenido hacia el siguiente comando.
# 3. bash interpreta y ejecuta el script.

RUN apt install -y nodejs
# el paquete oficial de NodeSource, también instala npm como dependencia.

COPY . .

RUN npm install
# descarga e instala las dependencias específicas del proyecto, definidas en package.json.

RUN npm run build

RUN npm install -g serve

# Exec form:
CMD ["serve", "-s", "-l", "5001", "build"]