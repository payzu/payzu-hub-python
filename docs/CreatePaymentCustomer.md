# CreatePaymentCustomer

Quem vai pagar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome de quem paga. | 
**document** | **str** | CPF ou CNPJ, com ou sem pontuação. O dígito verificador é conferido. | 
**email** | **str** | E-mail de quem paga. | [optional] 
**phone** | **str** | Telefone de quem paga. | [optional] 

## Example

```python
from payzu_hub.models.create_payment_customer import CreatePaymentCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePaymentCustomer from a JSON string
create_payment_customer_instance = CreatePaymentCustomer.from_json(json)
# print the JSON string representation of the object
print(CreatePaymentCustomer.to_json())

# convert the object into a dict
create_payment_customer_dict = create_payment_customer_instance.to_dict()
# create an instance of CreatePaymentCustomer from a dict
create_payment_customer_from_dict = CreatePaymentCustomer.from_dict(create_payment_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


