# Style guide do projeto 
## Linguagem Typescript
### Variáveis
```
Sempre adicione a tipagem primitiva

```

```
//Ruim
  nome = "calleri ridiculo";
  nome: any = "Calleri ridiculo"

//Bom
nome: string = "Tchongomongo"


```

---
```
  Evite o uso do ELSE
```

```
//ruim
  if(a==b)
    console.log('iguais')
  else
    console.log('diferentes')

//bom
  if(a==b)
    console.log('iguais')
  if (a!=b)
    console.log('diferentes')
```

###   tipagem variável

```
nunca utilizar var, sempre let ou const
```

