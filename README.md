<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>محلات الحاج مسعد قاسم الغالظي للتجارة العامة والتبريد</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            box-sizing: border-box;
        }
        
        @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700&display=swap');
        
        * {
            font-family: 'Cairo', sans-serif;
        }
        
        .hero-gradient {
            background: linear-gradient(135deg, #1e40af 0%, #3b82f6 50%, #60a5fa 100%);
        }
        
        .card-hover {
            transition: all 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }
        
        .fade-in {
            animation: fadeIn 0.8s ease-in;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .pulse-animation {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Header -->
    <header class="bg-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-4">
            <div class="flex justify-between items-center">
                <div class="flex items-center space-x-4 space-x-reverse">
                    <div class="bg-blue-600 text-white p-3 rounded-full">
                        <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 2L2 7v10c0 5.55 3.84 9.74 9 11 5.16-1.26 9-5.45 9-11V7l-10-5z"/>
                        </svg>
                    </div>
                    <div>
                        <h1 class="text-xl font-bold text-gray-800">محلات الحاج مسعد قاسم الغالظي</h1>
                        <p class="text-sm text-gray-600">للتجارة العامة والتبريد</p>
                    </div>
                </div>
                <nav class="hidden md:flex space-x-6 space-x-reverse">
                    <a href="#home" class="text-gray-700 hover:text-blue-600 transition-colors">الرئيسية</a>
                    <a href="#services" class="text-gray-700 hover:text-blue-600 transition-colors">خدماتنا</a>
                    <a href="#products" class="text-gray-700 hover:text-blue-600 transition-colors">منتجاتنا</a>
                    <a href="#contact" class="text-gray-700 hover:text-blue-600 transition-colors">اتصل بنا</a>
                </nav>
                <button id="menuBtn" class="md:hidden text-gray-700">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
        </div>
        
        <!-- Mobile Menu -->
        <div id="mobileMenu" class="hidden md:hidden bg-white border-t">
            <div class="px-4 py-2 space-y-2">
                <a href="#home" class="block py-2 text-gray-700 hover:text-blue-600">الرئيسية</a>
                <a href="#services" class="block py-2 text-gray-700 hover:text-blue-600">خدماتنا</a>
                <a href="#products" class="block py-2 text-gray-700 hover:text-blue-600">منتجاتنا</a>
                <a href="#contact" class="block py-2 text-gray-700 hover:text-blue-600">اتصل بنا</a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero-gradient text-white py-20">
        <div class="container mx-auto px-4 text-center">
            <div class="fade-in">
                <h2 class="text-4xl md:text-6xl font-bold mb-6">محلات الحاج مسعد قاسم الغالظي</h2>
                <p class="text-xl md:text-2xl mb-4">للتجارة العامة والتبريد</p>
                <p class="text-lg mb-8 opacity-90">مدينة العوابل الشعيب</p>
                <div class="flex flex-col md:flex-row gap-4 justify-center items-center">
                    <button onclick="scrollToSection('services')" class="bg-white text-blue-600 px-8 py-3 rounded-full font-semibold hover:bg-gray-100 transition-colors pulse-animation">
                        اكتشف خدماتنا
                    </button>
                    <button onclick="scrollToSection('contact')" class="border-2 border-white text-white px-8 py-3 rounded-full font-semibold hover:bg-white hover:text-blue-600 transition-colors">
                        اتصل بنا الآن
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h3 class="text-3xl font-bold text-gray-800 mb-4">من نحن</h3>
                <div class="w-24 h-1 bg-blue-600 mx-auto mb-6"></div>
            </div>
            <div class="max-w-4xl mx-auto text-center">
                <p class="text-lg text-gray-700 leading-relaxed mb-8">
                    محلات الحاج مسعد قاسم الغالظي هي واحدة من أعرق المحلات التجارية في مدينة العوابل الشعيب، 
                    نتخصص في التجارة العامة وأنظمة التبريد والتكييف. نفخر بخدمة المجتمع المحلي منذ سنوات عديدة 
                    بأعلى معايير الجودة والمصداقية.
                </p>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="text-center">
                        <div class="bg-blue-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                            <svg class="w-8 h-8 text-blue-600" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                            </svg>
                        </div>
                        <h4 class="font-semibold text-gray-800 mb-2">جودة عالية</h4>
                        <p class="text-gray-600">نقدم منتجات وخدمات بأعلى معايير الجودة</p>
                    </div>
                    <div class="text-center">
                        <div class="bg-green-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                            <svg class="w-8 h-8 text-green-600" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                        </div>
                        <h4 class="font-semibold text-gray-800 mb-2">خبرة واسعة</h4>
                        <p class="text-gray-600">سنوات من الخبرة في مجال التجارة والتبريد</p>
                    </div>
                    <div class="text-center">
                        <div class="bg-orange-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                            <svg class="w-8 h-8 text-orange-600" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
                            </svg>
                        </div>
                        <h4 class="font-semibold text-gray-800 mb-2">خدمة ممتازة</h4>
                        <p class="text-gray-600">نهتم برضا عملائنا ونقدم أفضل خدمة</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h3 class="text-3xl font-bold text-gray-800 mb-4">خدماتنا</h3>
                <div class="w-24 h-1 bg-blue-600 mx-auto mb-6"></div>
                <p class="text-gray-600 max-w-2xl mx-auto">نقدم مجموعة شاملة من الخدمات في مجال التجارة العامة وأنظمة التبريد</p>
            </div>
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-white p-6 rounded-lg shadow-md card-hover">
                    <div class="text-blue-600 mb-4">
                        <svg class="w-12 h-12" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm-7 14c-2.76 0-5-2.24-5-5s2.24-5 5-5 5 2.24 5 5-2.24 5-5 5z"/>
                        </svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-800 mb-3">أنظمة التكييف</h4>
                    <p class="text-gray-600 mb-4">تركيب وصيانة أنظمة التكييف المركزي والمنفصل بأحدث التقنيات</p>
                    <button onclick="showServiceDetails('تكييف')" class="text-blue-600 font-semibold hover:text-blue-800">اقرأ المزيد ←</button>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-md card-hover">
                    <div class="text-green-600 mb-4">
                        <svg class="w-12 h-12" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M5 6h14l-1-1V3c0-.55-.45-1-1-1H7c-.55 0-1 .45-1 1v2L5 6zm2.5 12c-.83 0-1.5-.67-1.5-1.5S6.67 15 7.5 15s1.5.67 1.5 1.5S8.33 18 7.5 18zm9 0c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5z"/>
                        </svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-800 mb-3">التجارة العامة</h4>
                    <p class="text-gray-600 mb-4">توفير مختلف السلع والمنتجات التجارية بأسعار تنافسية</p>
                    <button onclick="showServiceDetails('تجارة')" class="text-blue-600 font-semibold hover:text-blue-800">اقرأ المزيد ←</button>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-md card-hover">
                    <div class="text-purple-600 mb-4">
                        <svg class="w-12 h-12" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M19 7h-3V6a4 4 0 0 0-8 0v1H5a1 1 0 0 0-1 1v11a3 3 0 0 0 3 3h10a3 3 0 0 0 3-3V8a1 1 0 0 0-1-1zM10 6a2 2 0 0 1 4 0v1h-4V6zm2 10a2 2 0 1 1 2-2 2 2 0 0 1-2 2z"/>
                        </svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-800 mb-3">أنظمة التبريد</h4>
                    <p class="text-gray-600 mb-4">تركيب وصيانة الثلاجات والمجمدات التجارية والمنزلية</p>
                    <button onclick="showServiceDetails('تبريد')" class="text-blue-600 font-semibold hover:text-blue-800">اقرأ المزيد ←</button>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-md card-hover">
                    <div class="text-red-600 mb-4">
                        <svg class="w-12 h-12" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                        </svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-800 mb-3">الصيانة الدورية</h4>
                    <p class="text-gray-600 mb-4">خدمات الصيانة الدورية والطارئة لجميع الأجهزة</p>
                    <button onclick="showServiceDetails('صيانة')" class="text-blue-600 font-semibold hover:text-blue-800">اقرأ المزيد ←</button>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-md card-hover">
                    <div class="text-yellow-600 mb-4">
                        <svg class="w-12 h-12" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.94-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z"/>
                        </svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-800 mb-3">الاستشارات الفنية</h4>
                    <p class="text-gray-600 mb-4">تقديم الاستشارات الفنية المتخصصة في مجال التبريد والتكييف</p>
                    <button onclick="showServiceDetails('استشارات')" class="text-blue-600 font-semibold hover:text-blue-800">اقرأ المزيد ←</button>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-md card-hover">
                    <div class="text-indigo-600 mb-4">
                        <svg class="w-12 h-12" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                        </svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-800 mb-3">خدمة التوصيل</h4>
                    <p class="text-gray-600 mb-4">خدمة توصيل سريعة وآمنة لجميع المنتجات داخل المدينة</p>
                    <button onclick="showServiceDetails('توصيل')" class="text-blue-600 font-semibold hover:text-blue-800">اقرأ المزيد ←</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="products" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h3 class="text-3xl font-bold text-gray-800 mb-4">منتجاتنا</h3>
                <div class="w-24 h-1 bg-blue-600 mx-auto mb-6"></div>
                <p class="text-gray-600 max-w-2xl mx-auto">نوفر مجموعة متنوعة من المنتجات عالية الجودة</p>
            </div>
            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="bg-gray-50 p-6 rounded-lg text-center card-hover">
                    <div class="text-4xl mb-4">❄️</div>
                    <h4 class="font-semibold text-gray-800 mb-2">مكيفات الهواء</h4>
                    <p class="text-gray-600 text-sm">مكيفات منزلية وتجارية من أفضل الماركات العالمية</p>
                </div>
                <div class="bg-gray-50 p-6 rounded-lg text-center card-hover">
                    <div class="text-4xl mb-4">🧊</div>
                    <h4 class="font-semibold text-gray-800 mb-2">ثلاجات ومجمدات</h4>
                    <p class="text-gray-600 text-sm">ثلاجات منزلية وتجارية بأحجام وأشكال مختلفة</p>
                </div>
                <div class="bg-gray-50 p-6 rounded-lg text-center card-hover">
                    <div class="text-4xl mb-4">🔧</div>
                    <h4 class="font-semibold text-gray-800 mb-2">قطع الغيار</h4>
                    <p class="text-gray-600 text-sm">قطع غيار أصلية لجميع أنواع أجهزة التبريد والتكييف</p>
                </div>
                <div class="bg-gray-50 p-6 rounded-lg text-center card-hover">
                    <div class="text-4xl mb-4">🏪</div>
                    <h4 class="font-semibold text-gray-800 mb-2">سلع عامة</h4>
                    <p class="text-gray-600 text-sm">مختلف السلع والمنتجات التجارية والاستهلاكية</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-gray-800 text-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h3 class="text-3xl font-bold mb-4">اتصل بنا</h3>
                <div class="w-24 h-1 bg-blue-400 mx-auto mb-6"></div>
                <p class="text-gray-300 max-w-2xl mx-auto">نحن هنا لخدمتكم، لا تترددوا في التواصل معنا</p>
            </div>
            <div class="grid md:grid-cols-2 gap-12">
                <div>
                    <h4 class="text-xl font-semibold mb-6">معلومات التواصل</h4>
                    <div class="space-y-4">
                        <div class="flex items-center space-x-4 space-x-reverse">
                            <div class="bg-blue-600 p-3 rounded-full">
                                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                                    <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
                                </svg>
                            </div>
                            <div>
                                <h5 class="font-semibold">العنوان</h5>
                                <p class="text-gray-300">مدينة العوابل الشعيب</p>
                            </div>
                        </div>
                        <div class="flex items-center space-x-4 space-x-reverse">
                            <div class="bg-green-600 p-3 rounded-full">
                                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                                    <path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/>
                                </svg>
                            </div>
                            <div>
                                <h5 class="font-semibold">الهاتف</h5>
                                <p class="text-gray-300">متاح للاستفسارات</p>
                            </div>
                        </div>
                        <div class="flex items-center space-x-4 space-x-reverse">
                            <div class="bg-purple-600 p-3 rounded-full">
                                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                                    <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10h5v-2h-5c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8v1.43c0 .79-.71 1.57-1.5 1.57s-1.5-.78-1.5-1.57V12c0-2.76-2.24-5-5-5s-5 2.24-5 5 2.24 5 5 5c1.38 0 2.64-.56 3.54-1.47.65.89 1.77 1.47 2.96 1.47 1.97 0 3.5-1.53 3.5-3.57V12c0-5.52-4.48-10-10-10z"/>
                                </svg>
                            </div>
                            <div>
                                <h5 class="font-semibold">ساعات العمل</h5>
                                <p class="text-gray-300">السبت - الخميس: 8:00 ص - 10:00 م</p>
                            </div>
                        </div>
                    </div>
                </div>
                <div>
                    <h4 class="text-xl font-semibold mb-6">أرسل لنا رسالة</h4>
                    <form id="contactForm" class="space-y-4">
                        <div>
                            <input type="text" id="name" placeholder="الاسم الكامل" class="w-full p-3 rounded-lg bg-gray-700 text-white placeholder-gray-400 border border-gray-600 focus:border-blue-400 focus:outline-none">
                        </div>
                        <div>
                            <input type="tel" id="phone" placeholder="رقم الهاتف" class="w-full p-3 rounded-lg bg-gray-700 text-white placeholder-gray-400 border border-gray-600 focus:border-blue-400 focus:outline-none">
                        </div>
                        <div>
                            <select id="service" class="w-full p-3 rounded-lg bg-gray-700 text-white border border-gray-600 focus:border-blue-400 focus:outline-none">
                                <option value="">اختر الخدمة المطلوبة</option>
                                <option value="تكييف">أنظمة التكييف</option>
                                <option value="تبريد">أنظمة التبريد</option>
                                <option value="صيانة">الصيانة</option>
                                <option value="تجارة">التجارة العامة</option>
                                <option value="استشارة">استشارة فنية</option>
                            </select>
                        </div>
                        <div>
                            <textarea id="message" rows="4" placeholder="رسالتك" class="w-full p-3 rounded-lg bg-gray-700 text-white placeholder-gray-400 border border-gray-600 focus:border-blue-400 focus:outline-none resize-none"></textarea>
                        </div>
                        <button type="submit" class="w-full bg-blue-600 text-white py-3 rounded-lg font-semibold hover:bg-blue-700 transition-colors">
                            إرسال الرسالة
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-8">
        <div class="container mx-auto px-4">
            <div class="text-center">
                <div class="flex items-center justify-center space-x-4 space-x-reverse mb-4">
                    <div class="bg-blue-600 text-white p-2 rounded-full">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 2L2 7v10c0 5.55 3.84 9.74 9 11 5.16-1.26 9-5.45 9-11V7l-10-5z"/>
                        </svg>
                    </div>
                    <div>
                        <h3 class="text-lg font-bold">محلات الحاج مسعد قاسم الغالظي</h3>
                        <p class="text-sm text-gray-400">للتجارة العامة والتبريد</p>
                    </div>
                </div>
                <p class="text-gray-400 mb-4">مدينة العوابل الشعيب</p>
                <p class="text-gray-500 text-sm">© 2024 جميع الحقوق محفوظة - محلات الحاج مسعد قاسم الغالظي</p>
            </div>
        </div>
    </footer>

    <!-- Success Modal -->
    <div id="successModal" class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white p-8 rounded-lg max-w-md mx-4 text-center">
            <div class="text-green-600 mb-4">
                <svg class="w-16 h-16 mx-auto" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
            </div>
            <h3 class="text-xl font-bold text-gray-800 mb-2">تم الإرسال بنجاح!</h3>
            <p class="text-gray-600 mb-4">شكراً لتواصلكم معنا. سنقوم بالرد عليكم في أقرب وقت ممكن.</p>
            <button onclick="closeModal()" class="bg-blue-600 text-white px-6 py-2 rounded-lg hover:bg-blue-700 transition-colors">
                حسناً
            </button>
        </div>
    </div>

    <!-- Service Details Modal -->
    <div id="serviceModal" class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white p-8 rounded-lg max-w-2xl mx-4 max-h-96 overflow-y-auto">
            <div class="flex justify-between items-center mb-4">
                <h3 id="serviceTitle" class="text-2xl font-bold text-gray-800"></h3>
                <button onclick="closeServiceModal()" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            <div id="serviceContent" class="text-gray-600"></div>
        </div>
    </div>

    <script>
        // Mobile menu toggle
        document.getElementById('menuBtn').addEventListener('click', function() {
            const mobileMenu = document.getElementById('mobileMenu');
            mobileMenu.classList.toggle('hidden');
        });

        // Smooth scrolling
        function scrollToSection(sectionId) {
            document.getElementById(sectionId).scrollIntoView({
                behavior: 'smooth'
            });
        }

        // Contact form submission
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const name = document.getElementById('name').value;
            const phone = document.getElementById('phone').value;
            const service = document.getElementById('service').value;
            const message = document.getElementById('message').value;
            
            if (!name || !phone || !message) {
                alert('يرجى ملء جميع الحقول المطلوبة');
                return;
            }
            
            // Show success modal
            document.getElementById('successModal').classList.remove('hidden');
            
            // Reset form
            this.reset();
        });

        // Close modal
        function closeModal() {
            document.getElementById('successModal').classList.add('hidden');
        }

        // Service details
        const serviceDetails = {
            'تكييف': {
                title: 'أنظمة التكييف',
                content: `
                    <p class="mb-4">نقدم خدمات شاملة في مجال أنظمة التكييف تشمل:</p>
                    <ul class="list-disc list-inside space-y-2 mb-4">
                        <li>تركيب المكيفات المنزلية والتجارية</li>
                        <li>صيانة دورية وطارئة</li>
                        <li>تنظيف وتعقيم المكيفات</li>
                        <li>إصلاح الأعطال</li>
                        <li>استبدال قطع الغيار</li>
                    </ul>
                    <p>نعمل مع أفضل الماركات العالمية ونضمن جودة الخدمة والأسعار التنافسية.</p>
                `
            },
            'تجارة': {
                title: 'التجارة العامة',
                content: `
                    <p class="mb-4">نوفر مجموعة واسعة من السلع والمنتجات:</p>
                    <ul class="list-disc list-inside space-y-2 mb-4">
                        <li>الأجهزة الكهربائية المنزلية</li>
                        <li>مواد البناء والتشييد</li>
                        <li>الأدوات والمعدات</li>
                        <li>المنتجات الاستهلاكية</li>
                        <li>قطع الغيار المختلفة</li>
                    </ul>
                    <p>نحرص على توفير منتجات عالية الجودة بأسعار مناسبة لجميع العملاء.</p>
                `
            },
            'تبريد': {
                title: 'أنظمة التبريد',
                content: `
                    <p class="mb-4">خدمات متكاملة في مجال أنظمة التبريد:</p>
                    <ul class="list-disc list-inside space-y-2 mb-4">
                        <li>تركيب الثلاجات والمجمدات</li>
                        <li>صيانة أنظمة التبريد التجارية</li>
                        <li>إصلاح الثلاجات المنزلية</li>
                        <li>تركيب غرف التبريد</li>
                        <li>صيانة معدات المطاعم والفنادق</li>
                    </ul>
                    <p>فريق فني متخصص ومعتمد لضمان أفضل خدمة.</p>
                `
            },
            'صيانة': {
                title: 'الصيانة الدورية',
                content: `
                    <p class="mb-4">برامج صيانة شاملة ومتخصصة:</p>
                    <ul class="list-disc list-inside space-y-2 mb-4">
                        <li>صيانة دورية مجدولة</li>
                        <li>خدمة طوارئ 24/7</li>
                        <li>فحص وتشخيص الأعطال</li>
                        <li>تنظيف وتعقيم الأجهزة</li>
                        <li>استبدال الفلاتر والقطع المستهلكة</li>
                    </ul>
                    <p>عقود صيانة مرنة تناسب احتياجاتكم وميزانيتكم.</p>
                `
            },
            'استشارات': {
                title: 'الاستشارات الفنية',
                content: `
                    <p class="mb-4">استشارات فنية متخصصة في:</p>
                    <ul class="list-disc list-inside space-y-2 mb-4">
                        <li>اختيار أنظمة التكييف المناسبة</li>
                        <li>تصميم أنظمة التبريد</li>
                        <li>حساب الأحمال الحرارية</li>
                        <li>توفير الطاقة والكفاءة</li>
                        <li>التخطيط للمشاريع الكبيرة</li>
                    </ul>
                    <p>خبرة واسعة في المجال لضمان الحلول الأمثل لمشاريعكم.</p>
                `
            },
            'توصيل': {
                title: 'خدمة التوصيل',
                content: `
                    <p class="mb-4">خدمة توصيل سريعة وموثوقة:</p>
                    <ul class="list-disc list-inside space-y-2 mb-4">
                        <li>توصيل داخل مدينة العوابل الشعيب</li>
                        <li>توصيل سريع في نفس اليوم</li>
                        <li>تركيب وتشغيل الأجهزة</li>
                        <li>ضمان سلامة المنتجات</li>
                        <li>أسعار توصيل مناسبة</li>
                    </ul>
                    <p>فريق توصيل مدرب لضمان وصول منتجاتكم بأمان.</p>
                `
            }
        };

        function showServiceDetails(serviceType) {
            const service = serviceDetails[serviceType];
            if (service) {
                document.getElementById('serviceTitle').textContent = service.title;
                document.getElementById('serviceContent').innerHTML = service.content;
                document.getElementById('serviceModal').classList.remove('hidden');
            }
        }

        function closeServiceModal() {
            document.getElementById('serviceModal').classList.add('hidden');
        }

        // Close modals when clicking outside
        document.getElementById('successModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeModal();
            }
        });

        document.getElementById('serviceModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeServiceModal();
            }
        });

        // Smooth scroll for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth'
                    });
                }
                // Close mobile menu if open
                document.getElementById('mobileMenu').classList.add('hidden');
            });
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'988db40d64dbf4e5',t:'MTc1OTUwNzc2MC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>

