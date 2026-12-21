FROM golang:1.16

WORKDIR /usr/src/app

COPY . .

RUN go build

# le dice a quien inspeccione la imagen: «Esta aplicación utiliza el puerto 8080».
EXPOSE 8080

CMD ["./server"]