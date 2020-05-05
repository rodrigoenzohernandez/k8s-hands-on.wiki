# Welcome to the k8s-hands-on wiki!

## ¿Cómo probar el funcionamiento?

### Precondiciones:

* Tener instalado kubectl
* Tener instalado docker
* Tener instalado minikube o algún otra herramienta para la adminsitración de clusters
* Tener creado un cluster

### 

**1)** Descargar el repo: `git clone https://github.com/rodrigoenzohernandez/k8s-hands-on.git`

**2)** Creamos las imágenes que serán consumidas por los manifiestos de k8s:
**2.1. Imagen Back End**

`rohernandez@rohernandezOmen:~/Escritorio/kubernetes/k8s-hands-on/backend$ docker build -t backend-k8s-hands-on:v1 -f Dockerfile .`

**2.2. Imagen Front End**

`rohernandez@rohernandezOmen:~/Escritorio/kubernetes/k8s-hands-on/frontend$ docker build -t frontend-k8s-hands-on:v1 -f Dockerfile .`

**3)** Aplicamos los manifiestos .yaml

**3.1 Backend**

`rohernandez@rohernandezOmen:~/Escritorio/kubernetes/k8s-hands-on/backend$ kubectl apply -f backend.yaml`

**3.2 Frontend**

`rohernandez@rohernandezOmen:~/Escritorio/kubernetes/k8s-hands-on/backend$ kubectl apply -f frontend.yaml`


**4)** Probamos el funcionamiento. En un navegador ingresamos la IP de nuestro equipo : el puerto que expone el servicio nodeport (Para saberlo lo realizamos con el comando `kubectl get svc`

Por ejemplo: http://192.168.0.161:32356/

![](https://github.com/rodrigoenzohernandez/k8s-hands-on/blob/master/wiki/Test.png)