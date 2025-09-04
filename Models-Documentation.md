### Go to repo
```cd endoreg-db```

### Clean previous build output
```rm -rf docs/production/html docs/production/doctrees docs/production/api```

### Re-generate API stubs for your models into docs/production/api  _<- need to cross check_
```sphinx-apidoc -f -e -o docs/production/api endoreg_db/models```

### Build the HTML site
```Run python3 -m http.server --directory docs/production/html 8000```