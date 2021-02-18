# Modelos (models)



### Usuario
> **Atributos**
> *  cpf :**String**
> *  login :**String**    
> *  nome :**String**     
> *  senha :**String**    
> *  telefone :**String** 



***



### Conta

> **Atributos**
> - tipo :**String**
> - numero :**String**
> - saldo :**Double**
> - descricao :**String**
> - usuario_id
>> - Usuario :**MODEL**

***

### Plano de Conta

> **Atributos**
> - usuario_id
> - descricao


***


### Lançamentos

> **Atributos**
> - id_plano_conta
> - id_conta_origem
> - id_conta_destino
> - data (Date)
> - valor