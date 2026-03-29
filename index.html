<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { font-family: 'Segoe UI', sans-serif; background-color: #fff5f7; display: flex; justify-content: center; padding: 20px; }
        .card { background: white; width: 100%; max-width: 450px; padding: 25px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); text-align: center; }
        h2 { color: #d81b60; }
        .price-badge { font-size: 22px; color: #d81b60; font-weight: bold; margin: 10px 0; border: 2px dashed #d81b60; padding: 10px; border-radius: 10px; }
        label { display: block; text-align: right; font-weight: bold; margin-top: 10px; }
        input, select { width: 100%; padding: 12px; margin: 8px 0; border: 1px solid #ddd; border-radius: 10px; box-sizing: border-box; font-size: 16px; }
        .btn-submit { width: 100%; padding: 15px; background: #d81b60; color: white; border: none; border-radius: 10px; font-size: 18px; font-weight: bold; cursor: pointer; margin-top: 10px; }
        .payment-section { display: none; margin-top: 20px; border-top: 2px solid #fce4ec; padding-top: 20px; }
        .btn-pay { width: 100%; padding: 15px; border: none; border-radius: 10px; cursor: pointer; font-weight: bold; font-size: 18px; margin-top: 10px; text-decoration: none; display: flex; align-items: center; justify-content: center; }
        .bit { background-color: #2bbbad; color: white; }
        .paybox { background-color: #1e3a8a; color: white; }
        #totalLive { color: #d81b60; font-weight: bold; }
    </style>
</head>
<body>

<div class="card">
    <h2>הזמנת אדמוניות 🌸</h2>
    <div class="price-badge">זר אחד = 65 ₪</div>
    
    <form id="orderForm">
        <input type="text" name="fullName" placeholder="שם מלא" required>
        <input type="tel" name="phone" placeholder="טלפון" required>
        
        <label>עיר חלוקה:</label>
        <select name="area" id="areaSelect" required>
            <option value="" disabled selected>בחרו עיר...</option>
            <option value="ירושלים">ירושלים</option>
            <option value="תל אביב - יפו">תל אביב - יפו</option>
            <option value="חיפה">חיפה</option>
            <option value="ראשון לציון">ראשון לציון</option>
            <option value="פתח תקווה">פתח תקווה</option>
            <option value="אשדוד">אשדוד</option>
            <option value="נתניה">נתניה</option>
            <option value="בני ברק">בני ברק</option>
            <option value="באר שבע">באר שבע</option>
            <option value="חולון">חולון</option>
            <option value="רמת גן">רמת גן</option>
            <option value="אשקלון">אשקלון</option>
            <option value="רחובות">רחובות</option>
            <option value="בית שמש">בית שמש</option>
        </select>

        <label>כמות זרים:</label>
        <input type="number" name="quantity" id="quantityInput" min="1" value="1" oninput="updateLiveTotal()" required>

        <div style="text-align: right; margin: 5px 0;">
            <span>לתשלום כעת: </span><span id="totalLive">65</span><span> ₪</span>
        </div>

        <input type="text" name="street" placeholder="כתובת מדויקת (רחוב ומספר)" required>
        
        <button type="submit" class="btn-submit" id="submitBtn">אישור והצגת אפשרויות תשלום</button>
    </form>

    <div id="loader" style="display:none; margin: 20px;">מעבד נתונים...</div>

    <div id="paymentSection" class="payment-section">
        <h3 id="finalInvoice" style="color: #d81b60;"></h3>
        <p>נא לבצע תשלום באחת האפליקציות:</p>
        
        <a id="bitBtn" href="#" target="_blank" class="btn-pay bit">שלם ב-Bit</a>
        <a id="payboxBtn" href="#" target="_blank" class="btn-pay paybox">שלם ב-PayBox</a>
    </div>
</div>

<script>
    const UNIT_PRICE = 65;

    // עדכון מחיר בזמן אמת בתוך הטופס
    function updateLiveTotal() {
        const qty = document.getElementById('quantityInput').value;
        document.getElementById('totalLive').innerText = qty * UNIT_PRICE;
    }

    const form = document.getElementById('orderForm');
    const paymentSection = document.getElementById('paymentSection');

    form.addEventListener('submit', function(e) {
        e.preventDefault();
        
        const qty = document.getElementById('quantityInput').value;
        const total = qty * UNIT_PRICE;

        document.getElementById('submitBtn').style.display = 'none';
        document.getElementById('loader').style.display = 'block';

        google.script.run
            .withSuccessHandler(function() {
                document.getElementById('loader').style.display = 'none';
                form.style.display = 'none';
                
                // עדכון החשבונית הסופית במסך התשלום
                document.getElementById('finalInvoice').innerText = "סה\"כ לתשלום: " + total + " ₪";
                
                // עדכון קישורים (כולל הסכום המחושב)
                document.getElementById('bitBtn').href = "https://bitpay.co.il/app/pay?phone=0528894358&amount=" + total;
                document.getElementById('payboxBtn').href = "https://3ydbh.app.link/wxQdnuvkU1b"; // הקישור לקבוצה שלך
                
                paymentSection.style.display = 'block';
            })
            .processForm(this);
    });
</script>

</body>
</html>
