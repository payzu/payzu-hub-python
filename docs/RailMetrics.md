# RailMetrics


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** | Meio de pagamento. | 
**created** | **int** | Cobranças criadas no período. | 
**paid** | **int** | Cobranças do período que foram pagas, inclusive as estornadas depois. | 
**conversion_rate** | **int** | &#x60;paid / created&#x60;, em basis points. &#x60;null&#x60; sem cobranças. | 
**paid_amount** | **int** | Soma bruta do que foi pago. Em centavos. | 
**fee_amount** | **int** | Tarifa cobrada sobre as cobranças pagas, em centavos. A devolução depois não a devolve. | 
**net_amount** | **int** | &#x60;paidAmount − feeAmount&#x60;: o que as cobranças pagas creditaram, em centavos. | 
**average_ticket** | **int** | &#x60;paidAmount / paid&#x60;. &#x60;null&#x60; sem pagamentos. Em centavos. | 
**refunded_amount** | **int** | Devolvido ao pagador, inclusive estorno parcial. Em centavos. | 
**refund_rate** | **int** | Proporção estornada, em basis points. &#x60;null&#x60; sem base. | 
**disputed_amount** | **int** | Valor sob contestação MED. Em centavos. | 
**dispute_rate** | **int** | Proporção contestada, em basis points. &#x60;null&#x60; sem base. | 
**pending** | **int** | Cobranças do período ainda não pagas. | 
**pending_amount** | **int** | Soma das cobranças não pagas. Em centavos. | 
**refunded** | **int** | Cobranças com devolução, total ou parcial. | 

## Example

```python
from payzu_hub.models.rail_metrics import RailMetrics

# TODO update the JSON string below
json = "{}"
# create an instance of RailMetrics from a JSON string
rail_metrics_instance = RailMetrics.from_json(json)
# print the JSON string representation of the object
print(RailMetrics.to_json())

# convert the object into a dict
rail_metrics_dict = rail_metrics_instance.to_dict()
# create an instance of RailMetrics from a dict
rail_metrics_from_dict = RailMetrics.from_dict(rail_metrics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


