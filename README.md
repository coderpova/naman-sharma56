# naman-sharma56
this is my 13th repository
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Amazon Style Product View</title>
    <style>
        :root {
            --amazon-orange: #FF9900;
            --amazon-yellow: #FFD814;
            --amazon-dark: #131921;
            --link-blue: #007185;
            --price-red: #B12704;
        }

        body {
            font-family: "Amazon Ember", Arial, sans-serif;
            margin: 0;
            background-color: #fff;
            color: #0F1111;
        }

        .container {
            display: flex;
            max-width: 1200px;
            margin: 20px auto;
            padding: 0 20px;
            gap: 40px;
        }

        /* Left Column: Media */
        .image-section {
            flex: 1;
            text-align: center;
        }

        .main-image {
            width: 100%;
            max-width: 450px;
            border: 1px solid #eee;
            padding: 10px;
            aspect-ratio: 1/1;
            object-fit: contain;
        }

        .video-embed {
            margin-top: 20px;
            border-radius: 8px;
            overflow: hidden;
            border: 1px solid #ddd;
        }

        /* Middle Column: Details */
        .details-section {
            flex: 1.5;
        }

        h1 { font-size: 24px; font-weight: 500; line-height: 32px; margin-top: 0; }
        .brand { color: var(--link-blue); font-size: 14px; text-decoration: none; }
        
        .price-row { margin: 15px 0; border-top: 1px solid #eee; padding-top: 15px; }
        .price { color: var(--price-red); font-size: 28px; font-weight: 400; }
        
        .bullet-points { padding-left: 20px; font-size: 14px; line-height: 20px; }
        .bullet-points li { margin-bottom: 8px; }

        /* Right Column: Buy Box */
        .buy-box {
            flex: 0.7;
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 20px;
            height: fit-content;
        }

        .btn {
            width: 100%;
            padding: 10px;
            border-radius: 20px;
            border: none;
            margin-bottom: 10px;
            font-size: 14px;
            cursor: pointer;
        }

        .btn-cart { background-color: var(--amazon-yellow); }
        .btn-buy { background-color: var(--amazon-orange); }

    </style>
</head>
<body>

    <div class="container">
        <div class="image-section">
            <img src="https://m.media-amazon.com/images/I/61j6N9U1YGL._AC_SL1000_.jpg" class="main-image" alt="555 Timer IC">
            <div class="video-embed">
                <iframe width="100%" height="250" src="https://www.youtube.com/embed/dQw4w9WgXcQ?controls=0" frameborder="0"></iframe>
            </div>
        </div>

        <div class="details-section">
            <a href="#" class="brand">Visit the TI Store</a>
            <h1>NE555 Precision Timer IC Chips - Professional Grade for Electronics Projects</h1>
            
            <div class="price-row">
                <span class="price">$0.99</span>
                <p>FREE returns</p>
            </div>

            <ul class="bullet-points">
                <li><b>High Performance:</b> Operates in both astable and monostable modes.</li>
                <li><b>Wide Supply Voltage:</b> Compatible with DC 5V to 15V circuits.</li>
                <li><b>Versatile Use:</b> Perfect for DIY projects, logic gates, and timing circuits.</li>
                <li><b>Reliable:</b> Manufactured for high stability and temperature resistance.</li>
            </ul>
        </div>

        <div class="buy-box">
            <div class="price" style="font-size: 18px;">$0.99</div>
            <p>Delivery <b>Tuesday, Feb 10</b></p>
            <button class="btn btn-cart">Add to Cart</button>
            <button class="btn btn-buy">Buy Now</button>
            <p style="font-size: 12px; color: #565959;">Ships from and sold by Amazon.com</p>
        </div>
    </div>

</body>
</html>
