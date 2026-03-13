ÉTS - LOG430 - Architecture logicielle - Hiver 2026

Étudiant(e) : Laurent St-Hilaire

# Questions
(Il est obligatoire d'ajouter du code, des captures d'écran ou des sorties de terminal pour illustrer chacune de vos réponses.)

## 1.    Lequel de ces fichiers Python représente la logique de la machine à états décrite dans les diagrammes du document arc42? Est-ce que son implémentation est complète ou y a-t-il des éléments qui manquent? Illustrez votre réponse avec des extraits de code.

Le fichier qui représente la logique de machine à états des diagrammes est le fichier order_saga_controller.py. Il s'occupe de boucler l'état actuel et faire la transition entre les états. Les parties manquantes sont l'appel du DeleteOrderHandler et de changer l'état à ORDER_DELETED.
```
while self.current_saga_state is not OrderSagaState.END:
            if self.current_saga_state == OrderSagaState.START:
                self.logger.debug("État initial")
                self.current_saga_state = self.create_order_handler.run()
            elif self.current_saga_state == OrderSagaState.ORDER_CREATED:
                self.decrease_stock_handler = DecreaseStockHandler(self.create_order_handler.order_id, order_data['items'])
                self.current_saga_state = self.decrease_stock_handler.run()
            elif self.current_saga_state == OrderSagaState.STOCK_DECREASED:
                self.create_payment_handler = CreatePaymentHandler(self.create_order_handler.order_id, order_data)
                self.current_saga_state = self.create_payment_handler.run()
            elif self.current_saga_state == OrderSagaState.STOCK_INCREASED:
                self.logger.debug("TODO: implémentez et utilisez la classe DeleteOrderHandler et ensuite changez à l'état ORDER_DELETED")
                self.current_saga_state = OrderSagaState.ORDER_DELETED
            elif self.current_saga_state is OrderSagaState.PAYMENT_CREATED or self.current_saga_state is OrderSagaState.ORDER_DELETED:
                self.logger.debug("Transition à l'état terminal")
                self.current_saga_state = OrderSagaState.END
            else:
                self.is_error_occurred = True
                self.logger.debug(f"L'état de la commande n'est pas valide : {self.current_saga_state}")
                self.current_saga_state = OrderSagaState.END
```
## 2.    Est-ce que le handler CreateOrderHandler connecte à une base de données directement pour créer des commandes? Illustrez votre réponse avec des extraits de code.
Le handler ne se connecte pas directement à la base de données pour créer les commandes puisqu'il effectue une requête api vers le store-manager.
```
response = requests.post(f'{config.API_GATEWAY_URL}/store-manager-api/orders',
            json=self.order_data,
            headers={'Content-Type': 'application/json'}
        )
```
## 3.     Quelle requête dans la collection Postman du Labo 05 correspond à l'endpoint appelé par CreateOrderHandler? Illustrez votre réponse avec des captures d'écran ou extraits de code.
La requête correspondante est la requête POST /orders .
```
response = requests.post(f'{config.API_GATEWAY_URL}/store-manager-api/orders',
                json=self.order_data,
                headers={'Content-Type': 'application/json'}
            )
```
![alt text](image.png)

## 4.     Quel endpoint avez-vous appelé pour modifier le stock? Quelles informations de la commande avez-vous utilisées? Illustrez votre réponse avec des extraits de code.
Pour modifier le stock il faut appeler le endpoint PUT /store-manager-api/stocks. Il faut fournir la liste d'items dont le stock doit être modifié ainsi que le signe de l'opération (soit une augmentation ou une diminution du stock.)
```
response = requests.put(f'{config.API_GATEWAY_URL}/store-manager-api/stocks',
                json={
                    "items": self.order_item_data,
                    "operation": "-"
                },
                headers={'Content-Type': 'application/json'}
            )
```
## 5.     Quel endpoint avez-vous appelé pour générer une transaction de paiement? Quelles informations de la commande avez-vous utilisées? Illustrez votre réponse avec des extraits de code.

Le endpoint appelé est POST /payments-api/payments. Il faut fournir le user, le id et le montant de la commande.
```
response = requests.post(f'{config.API_GATEWAY_URL}/payment-api/payments',
            json={
                "user_id": self.order_data['user_id'],
                "order_id": self.order_id,
                "amount": self.total_amount
            },
            headers={'Content-Type': 'application/json'}
        )
```
## 6.     Quelle est la différence entre appeler l'orchestrateur Saga et appeler directement les endpoints des services individuels? Quels sont les avantages et inconvénients de chaque approche? Illustrez votre réponse avec des captures d'écran ou extraits de code.

La différence entre appeler l'orchestrateur saga et appeler directement les services est que lorsqu'on appelle l'orchestrateur, le client fait un seul appel alors qu'il doit en faire plusieurs lorsqu'il appelle les endpoints individuellement. De plus, l'orchestrateur s'occupe des erreurs et des rollback ainsi que de s'assurer que les appels se font dans l'ordre. Cela permet d'assurer que le processus est toujours le même et qu'il soit cohérent. Par contre, si l'orchestrateur tombe en panne ou est très sollicité, cela peut ralentir le système par rapport aux appels direct.

![alt text](image-1.png)
