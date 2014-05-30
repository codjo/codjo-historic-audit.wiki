**Dans la partie datagen**
Insérer la balise ```<historic-audit-trail>``` dans les entity des tables concernées :
- L'attribut ```functionalKey``` correspond a la clé fonctionnelle permettant 
  d'identifier de manière unique les lignes modifiées, supprimées ou ajoutée.
- L'attribut ```auditClass``` contient le nom du valueObject da la table d'Audit.
    
Exemple :
```
<feature>
    ...
    <historic-audit-trail functionalKey="operationNumber,sellOperationNumber"
                          auditClass="net.codjo.log.data.DataAudit"/>
    ...
</feature>
```
