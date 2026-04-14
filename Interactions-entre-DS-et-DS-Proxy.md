Interaction des divers intervenants dans la gestion des pièces jointes, stockées sur un *Object storage* Openstack chez OVH.

Au boot de l'app, ou à la première requête (à vérifier), chaque processus ruby contacte l'Object Storage, pour obtenir un token d'authentification, valide 24h

## Ajout d'une PJ

```mermaid
sequenceDiagram
    participant C as client
    participant H as haproxy
    participant R as rails_app
    participant D as ds_proxy
    participant O as OVH bucket
    C->>H: POST dev.dn.gouv.fr/active_storage/direct_uploads
    H->>R: POST dev.dn.gouv.fr/active_storage/direct_uploads
    R-->>C: URL openstack (/v1/AUTH)
    C->>H: OPTIONS qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    H->>D: OPTIONS qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    D->>O: OPTIONS object_desc
    O-->>C: response
    C->>H: PUT qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    H->>D: PUT qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    D->>D: encrypt
    D->>O: PUT object_desc
    O-->>C: response
    C->>R: confirm successful upload
    R->>R: attach blob as attachment
```

## Récupération d'une PJ

```mermaid
sequenceDiagram
    participant C as client
    participant R as rails_app
    participant D as ds_proxy
    participant O as OVH bucket
    C->>R: GET dev.dn.gouv.fr/attachments/xxx?signed_id=yyy
    R->>C: GET qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    C->>D: GET qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    D->>O: GET object_desc
    O-->>D: response (encrypted)
    D->>D: decrypt
    D-->>C: response (clear)
```
## Suppression d'une PJ

```mermaid
sequenceDiagram
    participant C as client
    participant H as haproxy
    participant R as rails_app
    participant D as ds_proxy
    participant O as OVH bucket
    C->>H: DELETE dev.dn.gouv.fr/attachments/xxx?signed_id=yyy
    H->>R: DELETE dev.dn.gouv.fr/attachments/xxx?signed_id=yyy
    R-->>C: response 200
    R->>R: active storage DelayedPurgeJob
    R->>H: DELETE qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    H->>D: DELETE qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    D->>O: DELETE qa.dn.gouv.fr/v1/AUTH_xxx/object_desc
    O-->>H: response 200
    H-->>R: response 200
```
