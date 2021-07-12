# Pratiques de code

- pas de code mort
- le plus simple possible
  - pas d'injection de dépendance dans les constructeurs sauf si 2 implémentations différentes (hors tests) sont injectés
  - on mock directement les dépendances concernées (parce que ruby, c'est magique)

```
# Non
def initializer(http_service)
 @http_service = http_service
end

def get
  @http_service.get(url)
end

# Oui
def get
  Typhoeus.get(url)
end

# spec

Typhoeus.stub('www.example.com').and_return(response)
## ou encore
expect(Service).to receive(:do_stuff).and_return(true)
## ou même
expect_any_instance_of(Procedure).to receive(:procedure_overview).and_return(procedure_overview)
```

- testé

# Relecture de code

- Le relecteur d'une PR peut prendre la main pour faire les modifs de formes
- Les modifs de formes non détectées automatiquement sont optionnelles
- On cherche à faire des petites PRs
- Néanmoins, les commits de clean sont autorisés au sein de ces petites PRs
- Les remarques sur l’amélioration du code ne concernant pas directement la PR sont optionnelles
- On peut proder par GitHub