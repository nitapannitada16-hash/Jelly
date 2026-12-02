# Jelly

## ระบบ Auto Check สินค้า Shelf หน้าร้าน (เดโม)

`index.html` is a single-file interactive demo of the front-store shelf auto-check flow:

1. **SHELF STOCK หน้าร้าน** – shelf quantity per item, with a MIN SET for each
2. **CHECK MINIMUM** – runs automatically every 5 store-minutes (NO → loop back and keep watching)
3. **NOTIFY** – raised when shelf stock is below MIN SET
4. **สร้างใบเบิกสินค้า** – a requisition slip is created automatically to refill the shelf to full
5. **หน่วยคลัง หยิบ STOCK หลังร้าน** – the warehouse team picks from back-store stock (partial picks and out-of-stock are handled)
6. **หน่วยจัดเรียง** – the shelving team puts the goods back on the shelf, closing the loop

Open `index.html` in a browser. 1 second = 1 store-minute; speed, auto staff and manual actions
(sell, adjust MIN SET, check now, pick, arrange, receive stock) are in the page. All product data is sample data.
