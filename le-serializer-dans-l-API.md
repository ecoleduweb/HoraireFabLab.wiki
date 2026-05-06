# Le serializer avec Django REST Framework

## Introduction

En DRF (Django REST Framework), le serializer est un composant essentiel, car il permet de convertir les modèles Django en formats simples comme le JSON, et vice-versa. Il facilite la communication des données entre le backend et le frontend.

En plus de cela, le serializer joue un rôle crucial dans la validation des données. Il permet de s'assurer que les informations reçues respectent les contraintes définies (types, champs requis, formats, etc.) avant d'être utilisées ou enregistrées en base de données.

Ainsi, le serializer contribue à rendre les applications plus sécurisées, fiables et maintenables, en centralisant la logique de transformation et de validation des données.

## Principaux rôles du serializer

Dans DRF, le serializer remplit plusieurs fonctions essentielles dans le traitement des données :

- Conversion des données : il permet de convertir les objets Python en format JSON pour les envoyer au frontend, et vice-versa.

- Validation des données : il permet de vérifier automatiquement que les données reçues sont valides (champs obligatoires, types de données corrects, contraintes définies dans le modèle).

- Sécurisation des données : il permet d'empêcher la modification de certains champs grâce à l'attribut (read_only), ce qui protège des données sensibles comme la date de création.

## Utilisation du Serialize dans mon projet HoraireFABLAB

Voici comment le serializer a été utilisé dans ce projet, en prenant l'objet Event comme exemple.

**1. Création du fichier event_serializer.py**:

   On a créé un fichier event_serializer.py dans un dossier serializers. Ce fichier contient la configuration et les validations de l'objet Event.

```from rest_framework import serializers
from api.models import Event
from api.utils.sanitize import sanitize


class EventSerializer(serializers.ModelSerializer):
    name = serializers.CharField(required=True)
    event_date = serializers.DateField(required=True)

    created_at = serializers.DateTimeField(read_only=True)

    class Meta:
        model = Event
        fields = ["id", "name", "event_date", "created_at"]
        read_only_fields = ["id", "created_at"]

    def to_internal_value(self, data):
        ret = super().to_internal_value(data)

        if 'name' in ret and isinstance(ret['name'], str):
            ret['name'] = sanitize(ret['name'])

        return ret
```

- name = serializers.CharField(required=True) : le champ name est obligatoire. Sans lui, la requête sera automatiquement rejetée avec une erreur 400.

- created_at = serializers.DateTimeField(read_only=True) : ce champ ne peut pas être modifié par le client. Il est géré uniquement par le serveur.

La classe Meta permet de configurer comment le modèle Event doit être sérialisé

- fields : les champs qu'on choisit d'exposer dans l'API. Ce ne sont pas forcément tous les champs du modèle, on expose uniquement ce dont le frontend a besoin.

- read_only_fields : les champs qu'on ne peut pas modifier. À noter qu'on peut définir read_only directement sur le champ (comme created_at ci-dessus) ou dans la Meta, les deux approches produisent le même résultat, mais la Meta est plus concise quand il y a plusieurs champs.

La méthode to_internal_value permet de valider et de nettoyer les données entrantes avant qu'elles soient utilisées :

- super().to_internal_value(data) exécute la validation standard de DRF (types, champs requis, etc.).

- Elle vérifie ensuite que le champ name est bien une string, puis applique sanitize(), une fonction utilitaire du projet qui supprime les balises HTML et les scripts malveillants (XSS),avant la sauvegarde en base de données.

**2. Utilisation dans event_service.py**

Dans le service, on utilise EventSerializer uniquement pour formater la sortie, convertir un objet Python en dict JSON-compatible afin que la vue puisse retourner une réponse lisible par l'API.


``` 
def update_event(self,event: Event)-> dict:

        if event.event_date< date.today():
            raise ValidationError({
                "detail": "La date de l'évènement ne peut pas être dans le passé."
            })

        if self.repo.has_booked_slots_for_event(event.id):
            raise ValidationError({
                "detail": "Modification impossible: des inscriptions existent déjà."
            })

        try:
            event = self.repo.update_event(event)
        except IntegrityError as err:
            raise ValidationError({
                "event_date": "Un évènement existe déjà pour cette date."
            }) from err
        return EventSerializer(event).data
```

Ici le serializer ne valide rien. On ne passe pas data=, on passe directement l'objet Python. Il sert uniquement à la conversion.

Lorsqu'on veut retourner une liste, on utilise many=True pour sérialiser plusieurs objets à la fois :

      def get_all_events(self)-> list:
        events= self.repo.get_all_events()
        return EventSerializer(events, many=True).data

Sans many=True, le serializer s'attend à un seul objet. Avec many=True, il itère sur la liste et retourne une liste de dictionnaires JSON.

**3. Utilisation dans la vue event_controller.py**

Dans la vue, le serializer joue le rôle inverse il valide les données entrantes envoyées par le client avant de les transmettre au service.

```
@api_view(["PUT"])
@permission_classes([IsAuthenticated])
def update_event(request, event_id):
    try:
        if not service.get_event_by_id(event_id):
            return Response(status=status.HTTP_404_NOT_FOUND)

        serializer = EventSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        event = Event(**serializer.validated_data)
        event.id = event_id
        result = service.update_event(event)
        return Response(result, status=status.HTTP_200_OK)
    except ValidationError as e:
        return Response(e.detail, status=status.HTTP_400_BAD_REQUEST)
```

Cette méthode gère la modification d'un événement via l'API

- serializer = EventSerializer(data=request.data) : on passe data= pour indiquer qu'on reçoit des données entrantes du client (JSON). C'est ce data= qui distingue la désérialisation (validation) de la sérialisation (formatage).

- serializer.is_valid(raise_exception=True) : déclenche toutes les validations définies dans le serializer. Si une donnée est invalide, une erreur 400 est automatiquement retournée au client sans aller plus loin.

- event = Event(\*\*serializer.validated_data) : convertit les données validées et propres en objet Python, prêt à être utilisé par le service.

- event.id = event_id : l'id ne fait pas partie des données envoyées par le client (il vient de l'URL). On l'assigne manuellement ici pour que le service sache quel événement modifier.

- result = service.update_event(event) : le service exécute la logique métier et retourne un dict JSON-compatible (sérialisé via EventSerializer(event).data).

- return Response(result, status=status.HTTP_200_OK) : retourne la réponse JSON au client.

## Conclusion

Le serializer est donc bien plus qu'un simple convertisseur JSON. Il centralise trois responsabilités importantes : la validation des données entrantes, la sécurisation via read_only et la sanitisation, et la conversion des objets Python en JSON pour les réponses API. Dans ce projet, on le retrouve à trois niveaux distincts : dans le fichier serializer pour la configuration, dans le service pour formater les sorties, et dans la vue pour valider les entrées chaque utilisation ayant un rôle précis et complémentaire.
