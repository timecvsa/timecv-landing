<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تايـم سـيفـي</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- TikTok Pixel -->
    <script>
    !function(w,d,t){
      w.TiktokAnalyticsObject=t;
      var ttq=w[t]=w[t]||[];
      ttq.methods=["page","track","identify","instances","debug","on","off","once","ready","alias","group","enableCookie","disableCookie"],
      ttq.setAndDefer=function(t,e){t[e]=function(){t.push([e].concat(Array.prototype.slice.call(arguments,0)))}};
      for(var i=0;i<ttq.methods.length;i++)ttq.setAndDefer(ttq,ttq.methods[i]);
      ttq.load=function(e,n){
        var r="https://analytics.tiktok.com/i18n/pixel/events.js";
        ttq._i=ttq._i||{},ttq._i[e]=[],ttq._i[e]._u=r;
        var n=document.createElement("script");
        n.type="text/javascript",n.async=!0,n.src=r+"?sdkid="+e+"&lib="+t;
        var e=document.getElementsByTagName("script")[0];
        e.parentNode.insertBefore(n,e)
      };
      ttq.load('D3R4JM3C77U8M912SRL0');
      ttq.page();
    }(window, document, 'ttq');
    </script>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: system-ui, -apple-system, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a2a6c 0%, #b21f1f 50%, #fdbb2d 100%);
            color: #fff;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            text-align: center;
        }
        
        .container {
            max-width: 400px;
            width: 100%;
            animation: fadeIn 1s ease-in;
        }
        
        .profile {
            margin-bottom: 30px;
            padding: 20px;
        }
        
        .profile-img {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid rgba(255, 255, 255, 0.6);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            margin-bottom: 20px;
        }
        
        .profile-name {
            font-size: 28px;
            margin-bottom: 10px;
            font-weight: bold;
        }
        
        .profile-bio {
            font-size: 16px;
            line-height: 1.6;
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 12px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .links {
            width: 100%;
        }
        
        .link-item {
            background: rgba(255, 255, 255, 0.15);
            border-radius: 12px;
            margin-bottom: 15px;
            padding: 16px;
            transition: all 0.3s ease;
            border: 1px solid rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
        }
        
        .link-item:hover {
            background: rgba(255, 255, 255, 0.25);
            transform: translateY(-2px);
        }
        
        .link-item a {
            color: white;
            text-decoration: none;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 16px;
            font-weight: 500;
        }
        
        .link-icon {
            margin-left: 10px;
            font-size: 20px;
        }
        
        .whatsapp { color: #25D366; }
        .tiktok { color: #000000; }
        
        .footer {
            margin-top: 30px;
            font-size: 14px;
            opacity: 0.8;
        }
        
        .highlight {
            color: #fdbb2d;
            font-weight: bold;
        }
        
        .pulse {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="profile">
            <img src="https://i.ibb.co/wTQL4mK/1731545387736.png" alt="تايـم سـيفـي" class="profile-img">
            <h1 class="profile-name">تايـم سـيفـي</h1>
            <p class="profile-bio">
                سيرة ذاتية احترافية بـ<span class="highlight">30 ريال</span> فقط<br>
                والدفع بعد الاستلام<br>
                للطلب من خلال الواتس: <span class="highlight">0541013881</span>
            </p>
        </div>
        
        <div class="links">
            <div class="link-item pulse">
                <a href="https://wa.me/966541013881" target="_blank">
                    <i class="link-icon fab fa-whatsapp whatsapp"></i>
                    <span>تواصل معي على واتساب</span>
                </a>
            </div>
            
            <div class="link-item">
                <a href="https://www.tiktok.com/@timecv_sa" target="_blank">
                    <i class="link-icon fab fa-tiktok tiktok"></i>
                    <span>تابعني على تيك توك</span>
                </a>
            </div>
        </div>
        
        <div class="footer">
            <p>تايم سيفي</p>
        </div>
    </div>

    <script>
        console.log('Page loaded successfully');
        
        // TikTok Pixel Events
        function trackEvent(event, data) {
            if (typeof ttq !== 'undefined') {
                ttq.track(event, data);
            }
        }
        
        // Track page view
        trackEvent('ViewContent', {
            content_id: 'time_cv_landing',
            content_type: 'product'
        });
        
        // Add click listeners
        document.addEventListener('DOMContentLoaded', function() {
            const whatsappLink = document.querySelector('.link-item.pulse a');
            const tiktokLink = document.querySelector('.link-item:not(.pulse) a');
            
            whatsappLink.addEventListener('click', function(e) {
                trackEvent('Contact', {
                    content_id: 'whatsapp_click',
                    content_type: 'product',
                    value: 30,
                    currency: 'SAR'
                });
            });
            
            tiktokLink.addEventListener('click', function(e) {
                trackEvent('ViewContent', {
                    content_id: 'tiktok_profile_visit',
                    content_type: 'product'
                });
            });
        });
    </script>
</body>
</html>
