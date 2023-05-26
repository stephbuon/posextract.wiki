Databricks users may need to a) load spaCy explicitly while initiating the cluster and then b) running the below code in Shell: 

```
%sh
python -m spacy download en_core_web_sm
```