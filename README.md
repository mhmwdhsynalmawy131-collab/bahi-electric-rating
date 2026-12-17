<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>تقييم تجربتك - باهي إليكتريك</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Cairo', sans-serif; }
    .star-btn { transition: transform 0.15s ease, color 0.15s ease; }
    .star-btn:hover { transform: scale(1.12); }
    .star-btn:active { transform: scale(0.95); }
  </style>
</head>
<body class="bg-slate-100 min-h-screen flex items-center justify-center p-4 text-slate-800">
  <main class="w-full max-w-md bg-white rounded-3xl shadow-xl border border-slate-200 overflow-hidden">
    <div class="h-2 bg-gradient-to-l from-amber-500 via-blue-700 to-slate-900"></div>
    <div class="p-6 sm:p-8 text-center">
      <div class="mx-auto w-20 h-20 rounded-2xl bg-slate-900 text-amber-400 flex items-center justify-center shadow-md mb-4 border-2 border-amber-400/30">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-10 h-10" viewBox="0 0 24 24" fill="currentColor">
          <path d="M13 2L4 14h6l-1 8 9-12h-6l1-8z"/>
        </svg>
      </div>
      <h1 class="text-2xl font-extrabold text-slate-900">باهي إليكتريك</h1>
      <div class="my-5 border-t border-slate-100"></div>
      <h2 class="text-lg sm:text-xl font-bold text-slate-800 leading-relaxed">رأيك يهمنا.. إيه تقييمك لتجربتك معانا النهاردة؟</h2>

      <div id="stars-container" class="flex justify-center items-center gap-2 sm:gap-3 my-6" dir="ltr">
        <button type="button" data-rating="1" aria-label="1 نجمة" class="star-btn text-slate-300 focus:outline-none"><svg class="w-11 h-11 sm:w-12 sm:h-12 fill-current" viewBox="0 0 24 24"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg></button>
        <button type="button" data-rating="2" aria-label="2 نجوم" class="star-btn text-slate-300 focus:outline-none"><svg class="w-11 h-11 sm:w-12 sm:h-12 fill-current" viewBox="0 0 24 24"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg></button>
        <button type="button" data-rating="3" aria-label="3 نجوم" class="star-btn text-slate-300 focus:outline-none"><svg class="w-11 h-11 sm:w-12 sm:h-12 fill-current" viewBox="0 0 24 24"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg></button>
        <button type="button" data-rating="4" aria-label="4 نجوم" class="star-btn text-slate-300 focus:outline-none"><svg class="w-11 h-11 sm:w-12 sm:h-12 fill-current" viewBox="0 0 24 24"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg></button>
        <button type="button" data-rating="5" aria-label="5 نجوم" class="star-btn text-slate-300 focus:outline-none"><svg class="w-11 h-11 sm:w-12 sm:h-12 fill-current" viewBox="0 0 24 24"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg></button>
      </div>

      <p id="rating-status" class="text-sm font-semibold text-slate-500 min-h-[24px]">اختر عدد النجوم لتقييم تجربتك</p>

      <div id="positive-box" class="hidden mt-6 p-5 rounded-2xl bg-emerald-50 border border-emerald-200 text-center">
        <p class="text-base sm:text-lg font-bold text-emerald-900">شكراً لتقييمك الرائع! يسعدنا جداً مشاركة تجربتك الإيجابية على جوجل.</p>
        <a id="google-review-link" href="https://maps.app.goo.gl/nMwsuPtSzDatrJFg6" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center justify-center w-full py-3.5 px-5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-base shadow-md transition">اضغط هنا لإتمام التقييم على جوجل</a>
      </div>

      <div id="negative-box" class="hidden mt-6 p-5 rounded-2xl bg-amber-50/80 border border-amber-200 text-right">
        <h3 class="text-base sm:text-lg font-bold text-slate-900 leading-snug">نعتذر عن أي تقصير.. شاركنا المشكلة وسيتواصل معك المدير فوراً لحلها</h3>
        <form id="complaint-form" class="mt-4 space-y-3">
          <div><label for="name-input" class="block text-xs font-bold text-slate-700 mb-1">الاسم</label><input type="text" id="name-input" required placeholder="اكتب اسمك" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" /></div>
          <div><label for="phone-input" class="block text-xs font-bold text-slate-700 mb-1">رقم الموبايل</label><input type="tel" id="phone-input" required placeholder="010XXXXXXXX" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" /></div>
          <div><label for="details-input" class="block text-xs font-bold text-slate-700 mb-1">تفاصيل الشكوى</label><textarea id="details-input" rows="3" required placeholder="اكتب تفاصيل المشكلة..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-blue-600"></textarea></div>
          <button type="submit" class="w-full py-3.5 px-5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-bold text-base shadow-md transition">إرسال الشكوى للإدارة</button>
        </form>
      </div>
    </div>
    <div class="bg-slate-50 py-3 px-6 text-center border-t border-slate-100"><p class="text-xs text-slate-400">باهي إليكتريك</p></div>
  </main>

  <script>
    const GOOGLE_REVIEW_URL = "https://maps.app.goo.gl/nMwsuPtSzDatrJFg6";
    const MANAGER_WHATSAPP = "201023275060";

    const stars = document.querySelectorAll('.star-btn');
    const ratingStatus = document.getElementById('rating-status');
    const positiveBox = document.getElementById('positive-box');
    const negativeBox = document.getElementById('negative-box');
    const googleReviewLink = document.getElementById('google-review-link');
    const complaintForm = document.getElementById('complaint-form');

    googleReviewLink.href = GOOGLE_REVIEW_URL;
    let selectedRating = 0;

    function paintStars(count) {
      stars.forEach(function (star) {
        const value = parseInt(star.getAttribute('data-rating'), 10);
        if (value <= count) {
          star.classList.remove('text-slate-300');
          star.classList.add('text-amber-400');
        } else {
          star.classList.remove('text-amber-400');
          star.classList.add('text-slate-300');
        }
      });
    }

    stars.forEach(function (star) {
      star.addEventListener('click', function () {
        selectedRating = parseInt(star.getAttribute('data-rating'), 10);
        paintStars(selectedRating);
        ratingStatus.textContent = 'تقييمك: ' + selectedRating + ' من 5 نجوم';
        if (selectedRating >= 4) {
          negativeBox.classList.add('hidden');
          positiveBox.classList.remove('hidden');
        } else {
          positiveBox.classList.add('hidden');
          negativeBox.classList.remove('hidden');
        }
      });
    });

    complaintForm.addEventListener('submit', function (e) {
      e.preventDefault();
      const customerName = document.getElementById('name-input').value.trim();
      const customerPhone = document.getElementById('phone-input').value.trim();
      const complaintDetails = document.getElementById('details-input').value.trim();
      const rawText = 'شكوى عميل - باهي إليكتريك\n' +
        'التقييم: ' + selectedRating + ' نجوم\n' +
        'الاسم: ' + customerName + '\n' +
        'رقم الموبايل: ' + customerPhone + '\n' +
        'تفاصيل الشكوى: ' + complaintDetails;
      const waLink = 'https://wa.me/' + MANAGER_WHATSAPP + '?text=' + encodeURIComponent(rawText);
      window.open(waLink, '_blank', 'noopener,noreferrer');
    });
  </script>
</body>
</html>
