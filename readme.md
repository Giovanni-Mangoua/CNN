# CNN : Convolutional Neuronal Network
Dans le fichier Untitled10 je developpe des couches convolutionnelles pour l'extraction des caracteristiques
sur des images de Cat/Dog qui me donne une performance > 50% mais pas acces puissant. Dans ce fichier j'ai des classes tels que:
      -> Conv2D
      -> MaxPooling2D
      -> Relu
      -> Sigmoid
      -> BatchNorm
      -> Dropout
      -> Dense
      -> Sequential
Dans le fichier Untitled13 j'ai utilise ces memes classes pour faire de la reconnaissance des chiffres manuscrits en utilisant le dataset load_digits fourni par sklearn_datasets.Apres entrainnement ce dataset ne necessite pas l'utilisation des couches Conv2D, juste des couches Dense. Car les images sont de petites tailles
et ne contiennent pas de veritable caracteristiques.Performace >= 96%