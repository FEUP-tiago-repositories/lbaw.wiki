# ER

## A1

A motivação e contexto são detalhados, mas o texto é demasiado longo e comercial, perdendo clareza técnica. Poderia ser mais direto e conciso.
A secção de principais funcionalidades lista elementos relevantes, mas seria útil distinguir melhor as funcionalidades por tipo de utilizador, tornando a relação entre perfis e permissões mais clara. 

## A2

Nas prioridades deveria ser adotada a nomenclatura da checklist (Prototype, Product, Innovation).
Algumas user stories têm funções semelhantes ou redundantes (por exemplo, US206–US209 sobre pesquisa, o que poderia ser consolidado ou reestruturado para maior clareza.
Na TR11 o termo Responsividade é mais adequado.

## A3

Homepage deveria estar ou no topo ou centrado, sem outro componente no mesmo nível.
Na primeira wireframe, têm um exemplo concreto de "Up for a swim?". Como decidem o que colocar nessa zona, assumindo que é uma recomendação, antes do user se autenticar? As reservas do user talvez merecessem um lugar de destaque, de modo a que o botão estivesse sempre visivel, ou aparecesse algures algo como upcoming reservations? Na parte do calendário, na implementação, certifiquem-se que há uma legenda a identificar dias livres/ocupados, e semelhante para as horas.

# EBD

Sem editor.

## A4

US503 - existe schedule, capacity apenas dentro do space e não é por schedule

Não definem os diferentes roles do user.

Faltam alguns UK.

## A5

Faltam alguns atributos.

Subtipos de notificação não mostram PKs na notação compacta.

Rever notação compacta.

Algumas inconsistências em nomes de atributos.

Que é que aconteceria se um evento fosse editado ou cancelado antes de começar?

## A6

Se mostrarem recent bookings considerem juntar booking(customer_id) com data (e.g. (customer_id, booking_created_at))

Triggers: não existem para controlo de capacidade, validade de pagamento (estão em transactions).

Verificar sintaxe transactions.

Falta transaction para delete user e data anonimization.


