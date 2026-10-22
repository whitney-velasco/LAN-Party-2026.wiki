J-User : Jogador,UE-User: Utilizador da Universidade, R-User: Utilizador registrado, Non R-User: Utilizador no registrado, Ad : Administrador, Gst: Gestor de Torneio

- 1. **Use Case**

**Nome**: Inscriverse para assistir ao Evento

**Actores**: UE-User, R-User

1. Utilizador selecciona opção de "Assistir ao evento" 
2. O utilizador selecciona a data de preferencia para assistir (tem as opções de días do evento, no caso de ser 1 presenta únicamente aquela opção)
3. Depois de seleccionar a sua data de preferencia, o utilizador selecciona no botão "escolher método de pago"
4. Sistema mostra métodos de pago por cartão, mb way o presencial
5. Utilizador coloca a informação do método de pago
6. O sistema autoriza el pago
7. Sistema mostra mensagem de confirmação de assistencia
8. O Sistema envia via e-mail o bilhete de assistencia ao evento
9. Utilizador é redireccionado para a página principal

Extensões:

- 5.a.0) Utilizador selecciona cartão e coloca informação do cartão
- 5.a.1) Utilizador coloca informação do cartão
- 5.a.2) Sistema verifica a informação dada


- 5.b.0) Utilizador selecciona mbway e coloca número de telemóvel
- 5.b.1) Utilizador coloca número de telemóvel
- 5.b.2) Sistema manda solicitude de cobro ao MB-Way
- 5.b.3) Utilizador confirma que autorizó o pago


- 5.c.0) Utilizador selecciona pago presencial    
- 5.c.1) Utilizador é redireccionado para escolher entre ponto de pago de preferencia (mostra pontos específicos de venda dentro do mapa do sitio do evento)
- 5.c.2) Utilizador selecciona posto de preferencia
- 5.c.3) Sistema brinda uma lista de opções de horas para dar uma ideia da hora do pago (as horas são a partir das 10am e tem um interludio de 1h)
- 5.c.4) Utilizador confirma a ora deseada
- 5.c.5) Sistema confirma reserva de pagamento
- 5.c.6) Sistema envia e-mail de confirmação da informação da reserva




_- 2. Use case_

**Name**: Ingresar para ver um torneio

**Actor**: Non R-User, R-User- UE-User, Jogador, Ad, Gst

- 3. Name: Cancelar asistencia ao evento
   Actor: UÉ User, R-User

- 4. Name: Cancelar participação num torneio
   Actor: J-User