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

5.a) Utilizador selecciona cartão
- 5.a.1) Utilizador coloca informação do cartão
- 5.a.2) Sistema verifica a informação dada, retorna ao paso 6


5.b) Utilizador selecciona mb-way
- 1) Utilizador coloca número de telemóvel
- 2) Sistema manda solicitude de cobro ao MB-Way
- 3) Utilizador confirma que autorizó o pago, retorna ao paso 6


5.c) Utilizador selecciona pago presencial 
- 1) Utilizador é redireccionado para escolher entre ponto de pago de preferencia (mostra pontos específicos de venda dentro do mapa do sitio do evento)
- 2) Utilizador selecciona posto de preferencia
- 3) Sistema brinda uma lista de opções de horas para dar uma ideia da hora do pago (as horas são a partir das 10am e tem um interludio de 1h)
- 4) Utilizador confirma a ora deseada
- 5) Sistema confirma reserva de pagamento
- 6) Sistema envia e-mail de confirmação da informação da reserva, retorna ao paso 9

6.a) Sistema de pago falhou
- 1) Sistema mostra mensagem de pago não efectuado
- 2) Utilizador clica em "aceitar"
- 3) Sistema redericciona ao utilizador ao paso 4


- 2. **Use Case**

**Name**: Ingresar para ver um torneio

**Actor**: Non R-User, R-User- UE-User, Jogador, Ad, Gst

1. Utilizador selecciona a opção de "Ver Torneios"
2. Sistema mostra uma vista cuadrática dos torneios dividida em "futuros", "ativos" e "concluido"
3. Utilizador selecciona o torneio de preferencia


*Extensões:*

3.a) Utilizador selecciona evento "futuro"
- 1) Sistema mostra data e ora do torneio

3.b) Utilizador selecciona evento "ativo"
- 1) Sistema mostra stream do torneio em tempo real
- 2) Sistema mostra informação dos resultados actuales do torneio

3.c) Utilizador selecciona evento "concluido"
- 1) Sistema mostra vídeo do torneio que ja foi feito
- 2) Sistema mostra resultados do torneio

- 3. Name: Cancelar asistencia ao evento
   Actor: UÉ User, R-User

- 4. Name: Cancelar participação num torneio
   Actor: J-User