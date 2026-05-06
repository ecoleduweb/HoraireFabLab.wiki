<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Validation de Formulaire avec Felte + Yup (Svelte 5)</h1>
<blockquote>
<p><strong>Contexte :</strong> Ce document explique comment la validation des formulaires est implémentée dans ce projet.</p>
</blockquote>
<hr>
<h2>Pourquoi Felte + Yup ?</h2>

Outil | Rôle
-- | --
Felte | Gère l'état du formulaire, le submit, et l'affichage des erreurs
Yup | Définit les règles de validation (requis, format, longueur, etc.)


Ensemble, ils éliminent le besoin de gérer manuellement `onBlur`, `onChange` ou les messages d'erreur — Felte s'en charge automatiquement.
 
---
 
## Installation
 
```bash
npm install felte yup
```
 
---
 
## Structure du code
 
```
src/
├── models/
│   └── Reservation.ts           Interface du formulaire (ReservationForm)
├── validation/
│   └── reservation.validation.ts   Schéma Yup + createForm Felte
└── Components/Reservation/
    └── Form.svelte               Champs HTML avec name= pour Felte
```
 
---
 
## 1. Définir le modèle (`Reservation.ts`)
 
Le modèle TypeScript décrit les champs du formulaire. **Les noms des champs doivent correspondre exactement aux attributs `name=` des inputs HTML.**
 
```typescript
// src/models/Reservation.ts
 
export interface ReservationForm {
    clientFname:     string;
    clientLname:     string;
    clientEmail:     string;
    clientPhone:     string;
    item:            string;
    itemDescription: string;
    liabilityAccepted:  boolean;
    slot?:           TimeSlot;
}
```
 
---
 
## 2. Définir la validation (`reservation.validation.ts`)
 
Ce fichier contient deux choses :
1. Le **schéma Yup** — les règles de validation
2. La **fonction `validateReservationForm`** — qui crée le formulaire Felte
```typescript
// src/validation/reservation.validation.ts
 
import { createForm } from 'felte'
import * as yup from 'yup'
import type { ReservationForm } from '../models/Reservation.ts'
 
// ── 1. Schéma Yup 
const schema = yup.object().shape({
    clientFname: yup
        .string()
        .required('Le prénom est requis.')
        .min(2, 'Minimum 2 caractères.'),
 
    clientLname: yup
        .string()
        .trim()
        .required('Le nom est requis.')
        .min(2, 'Le nom doit comporter au moins 2 caractères.'),

   clientEmail: yup
        .string()
        .trim()
        .required('Le courriel est requis.')
        .matches(
            /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/,
            'Veuillez entrer une adresse courriel valide.'
        ),

    clientPhone: yup
        .string()
        .trim()
        .optional()
        .matches(
            /^(1)?\d{10}$/,
            'Le numéro doit contenir uniquement des chiffres (10 chiffres ou 11 avec le 1).'
        ),

    item: yup
        .string()
        .trim()
        .required("La description de l'objet est requise.")
        .min(3, "Veuillez décrire l'objet (min. 3 caractères)."),

    itemDescription: yup
        .string()
        .trim()
        .required('La description du bris est requise.')
        .min(10, 'Veuillez décrire le bris (min. 10 caractères).')
        .max(500, 'La description ne peut pas dépasser 500 caractères.'),

    liabilityAccepted: yup
        .boolean()
        .oneOf([true], 'Vous devez accepter la décharge de responsabilité.'),
})
 
// ── 2. Fonction createForm
export const validateReservationForm = (
    handleSubmit: (values: ReservationForm) => void,
    initialValues: ReservationForm
) => {
    return createForm<ReservationForm>({
        initialValues,
        validate: async (values) => {
            try {
                await schema.validate(values, { abortEarly: false })
                return {}
            } catch (err) {
                const errors: Partial<Record<keyof ReservationForm, string>> = {}
                if (err instanceof yup.ValidationError) {
                    err.inner.forEach((e) => {
                        if (e.path) errors[e.path as keyof ReservationForm] = e.message
                    })
                }
                return errors
            }
        },
        onSubmit: handleSubmit,
    })
}
 
// ── 3. Template initial vide
export const reservationTemplate = {
    generate: (): ReservationForm => ({
        clientFname:     "",
        clientLname:     "",
        clientEmail:     "",
        clientPhone:     "",
        item:            "",
        itemDescription: "",
        liabilityAccepted:  false,
        slot:            undefined,
    })
}
 
// ── 4. Type des erreurs
export type FormErrors = Partial<Record<keyof ReservationForm, string>>
```
 
>  `abortEarly: false` est **obligatoire** pour que Yup collecte **toutes** les erreurs en même temps au lieu de s'arrêter à la première.
 
---
 
## 3. Utiliser dans la page (`+page.svelte`)
 
La page ne fait que charger les données et les passer au composant `Form`. **Elle ne connaît pas Felte.**
 
```svelte
<script lang="ts">
  import { onMount }             from 'svelte';
  import Form                    from '../Components/Reservation/Form.svelte';
  import { fetchActiveEvent }    from '../services/EventService.ts';
  import { fetchAvailableSlots } from '../services/ReservationService.ts';
 
  let slots = $state([]);
 
  onMount(async () => {
    const event = await fetchActiveEvent();
    slots = await fetchAvailableSlots(event.id);
  });
</script>
 
<!-- Form reçoit juste slots — il gère tout le reste -->
<Form {slots} />
```
 
---
 
## 4. Composant autonome (`Form.svelte`)
 
`Form.svelte` contient **tout** : la balise `<form>`, Felte, la validation, l'appel API et le message de confirmation. Il ne reçoit qu'une seule prop : `slots`.
 
```svelte
<script lang="ts">
  import { validateReservationForm, reservationTemplate } from '../../validation/reservation.validation.ts'
  import { postReservation } from '../../services/ReservationService.ts'
  import type { TimeSlot }   from '../../models/TimeSlot.ts'
 
  interface Props { slots: TimeSlot[] }
  let { slots }: Props = $props();
 
  let selectedStartAt = $state('');
  const selectedSlot  = $derived(slots.find(s => s.startAt === selectedStartAt));
 
  // ── Soumission — appelée par Felte après validation réussie
  async function handleSubmit(values) {
    if (!selectedSlot) { submitError = 'Veuillez choisir une plage horaire.'; return; }
    await postReservation(values, selectedSlot);
    submitSuccess = true;
  }
 
  // ── Créer le formulaire Felte
  // form      : action Svelte à mettre sur <form use:form>
  // errors    : store réactif des erreurs par champ ($errors.clientFname)
  // setFields : modifier un champ sans <input> (ex : slot radio)
  const { form, errors, setFields } = validateReservationForm(
    handleSubmit,
    reservationTemplate.generate()
  );
 
  // ── Synchroniser le slot choisi dans Felte
  function handleSlotSelect(slot: TimeSlot) {
    selectedStartAt = slot.startAt;
    setFields('slot', slot, true); // true = valider immédiatement
  }
</script>
 
<!-- use:form connecte Felte au formulaire HTML -->
<form use:form>
  <input name="clientFname" type="text" />
  {#if $errors.clientFname}
    <span class="err">{$errors.clientFname}</span>
  {/if}
 
  <button type="submit">Confirmer la réservation</button>
</form>
```
 
> **Pourquoi tout dans `Form.svelte` ?**  
> Centraliser la logique dans le composant le rend réutilisable et garde `+page.svelte` simple. La page s'occupe uniquement du chargement des données.
 
> **Règle importante :** L'attribut `name=` sur chaque `<input>` **doit correspondre exactement** au nom du champ dans `ReservationForm`. C'est ce que Felte utilise pour lire et écrire les valeurs.
 
---
 
## 5. Cas spécial — champ sans input HTML (`slot`)
 
Le champ `slot` est sélectionné via des radio buttons stylisés, pas un `<input name="slot">` classique. Il faut donc le mettre à jour manuellement avec `setFields` :
 
```typescript
function handleSlotSelect(slot: TimeSlot) {
    selectedStartAt = slot.startAt
    setFields('slot', slot, true) // Felte valide le champ slot après cette ligne
}
```
 
Sans `setFields`, Felte ne saurait jamais que `slot` a été rempli et la validation échouerait.
 
---
 
## Résumé du flux
 
```
Utilisateur remplit le formulaire
        |
Felte lit les valeurs via name=
        |
Clic sur "Soumettre" (type="submit")
        |
Felte appelle validate() → Yup vérifie toutes les règles
        |
    ┌───────────────────────────────┐
    │ Erreurs ?  ->  $errors mis à   │
    │            jour, affichage    │
    │            des messages       │
    │                               │
    │ Valide  ?  ->  handleSubmit()  │
    │            appelé avec values │
    └───────────────────────────────┘
```
 
---
 
## Erreurs fréquentes
 
| Problème | Cause | Solution |
|----------|-------|----------|
| Le formulaire ne valide pas | `name=` absent ou incorrect sur un input | Vérifier que `name=` correspond au champ dans `ReservationForm` |
| `$errors.champ` toujours vide | `abortEarly: false` manquant | L'ajouter dans `schema.validate()` |
| `handleSubmit` jamais appelé | La validation échoue silencieusement | Vérifier la console — Yup peut lever une exception non catchée |
| Un champ sans input (ex: slot) ne valide pas | `setFields` non appelé | Appeler `setFields('slot', valeur, true)` quand la valeur change |
| Double appel de `validateReservationForm` | Appelé en dehors du `<script>` | S'assurer qu'il est appelé une seule fois dans `<script>` |
 
</body></html><!--EndFragment-->
</body>
</html>