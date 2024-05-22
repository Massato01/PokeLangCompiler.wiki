# Gramática Livre de Contexto

condicao -> id operador id | id operador num

expressao -> id "=" id | id "=" num

operador -> "=" | "!=" | ">" | "<"

numero -> [0-9]

argumento -> id | numero

tipo ->

---

- IF

```

eevee ( condicao ) { expressao }

```

- ELSE

```

espeon { expressao }

```

- FOR

```

forretress ( expressao ";" condicao ) { expressao }

```

- WHILE

```

poliwhirl ( condicao ) { expressao }

```

- INPUT

```

pokeball ( tipo )

```

- PRINT

```

pokedex ( argumento ) ";"

```
