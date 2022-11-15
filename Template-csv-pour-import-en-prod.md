## Préparation des fichiers
Les templates des fichiers d’import se trouvent dans le  répertoire 

    /groups/irset/archives/web/Irset_admin/data_to_import/csv

Il y a un template par type d’entité (onto_template.csv, study_template.csv, dataset_template.csv).
Pour créer un nouveau fichier : 
* Copier le fichier template correspondant au type de données que l’on souhaite importer et le renommer en indiquant le nom du viewer et en incrementant l’index (dataset_Hudeca004.csv)
* Ouvrir ce fichier avec excel  et copier les données issues de airtable au sein du fichier (en faisant attention de bien conserver les en-têtes initiales du fichier csv)
o	Pour les studies : copier les cellules de Title à PublicationStatus
o	Pour les datasets : copier les cellules de Title à FileName

NB : pour le fichier d’import dataset, les looms qui sont listés dans le fichier dataset_xxx.csv doivent être déposés dans le dossier 
    
    /groups/irset/archives/web/Irset_admin/loom pour que l’import se passe correctement

Une fois les fichiers préparés il faut passer par Genouest (Mateo) pour indiquer 1/ quelle commande passer  et 2/ sur quel fichier 

Exemple : commande d’import de dataset (load_dataset) sur le fichier dataset dataset_Hudeca01.csv
