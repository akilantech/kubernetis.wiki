Where will config map show up in pod description?

Enviroment

How it is configured in the pod yaml?

spec:
 container:
 - env: 
   - name: APP_COLOR
     value: pink

What is shortcut command for config map?

kubectl get cm

What is imperative way to create config map?

kubectl create cm webapp-color-map --from-literal=APP_COLOR=darkblue


## Secrets

How to refer secrets from Pod definition?

containers:
  - image: kodekloud/simple-webapp-mysql
    imagePullPolicy: Always
    name: webapp
    envFrom:
    - securityRef:
        name: db-secret

How to update config map in Pod definition file?

take value from below location

kubectl explain pods --recursive |grep envFrom |

how to refer secrets from pod definition file?

containers:
  - image: kodekloud/simple-webapp-mysql
    imagePullPolicy: Always
    name: webapp
    envFrom:
    - securityRef:
        name: db-secret
