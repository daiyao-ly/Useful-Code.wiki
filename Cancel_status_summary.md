Status: 
[order-Status](https://admin.shopee.ph/order/basic/84860300/49935499051140/): shopee admin 里面的左边的status
[Logistics_status](https://admin.shopee.ph/order/basic/84860300/49935499051140/): shopee admin 里面中间的status
SLS-Status: shopee logistics system 里面的绿色status
[SLS-Status](https://api.sls.shopee.ph/admin/logistic/117698096205)

1. Before payment and COD order cancellation: final BE status=invalid.
2. After payment (incl. buyer cancellation, seller cancellation, and system cancellation): final BE status=cancel.
> Buyer cancellation: before seller click ' arrange shipment'?
> Seller cancellation: _logistics period?
> System cancellation: include ACL1,2,3 and other scenarios like ????
3. Manual cancel through 'Mass upload' and 'Lost module'
> Mass upload: 
> > > logistics_status = ' Domestic_pick_up_fail' (Cancel in transit)
> > > logistics_status = ' Domestic_delivery_fail' (Cancel after LM inbound or delivered)
> Lost module:
> > > order_status = 'Lost'???

