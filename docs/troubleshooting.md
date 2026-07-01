## Blackbox Exporter indique une panne

Pour vérifier l’état HTTP d’un service supervisé :

```promql
probe_success
```

Pour vérifier uniquement le service de démonstration :

```promql
probe_success{instance="http://demo-web"}
```

Valeurs possibles :

```text
1 = service disponible
0 = service indisponible
```

Attention : dans `Status > Targets`, le job `blackbox-http` peut rester en état `UP`, car Prometheus arrive à contacter Blackbox Exporter.  
La disponibilité réelle du site testé se vérifie avec la métrique `probe_success`.