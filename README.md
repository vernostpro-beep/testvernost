<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vernost.Pro - Отчёт по тесту на верность</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .admin-only {
            display: none;
        }
        .admin-mode .admin-only {
            display: block;
        }
        .client-mode .admin-only {
            display: none;
        }
        .tab-content {
            display: none;
        }
        .tab-content.active {
            display: block;
        }
        .fade-in {
            animation: fadeIn 0.3s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        .highlight {
            background-color: #FFF9C4;
            transition: background-color 0.5s ease;
        }
    </style>
</head>
<body class="font-sans bg-gray-50 client-mode">
    <!-- Admin Mode Toggle -->
    <div class="fixed top-4 right-4 z-50">
        <button id="adminToggle" class="bg-purple-600 text-white px-4 py-2 rounded-lg shadow-lg hover:bg-purple-700 transition">
            <i class="fas fa-cog mr-2"></i>Режим админа
        </button>
    </div>

    <!-- Main Container -->
    <div class="container mx-auto px-4 py-8 max-w-4xl">
        <!-- Tabs Navigation -->
        <div class="admin-only mb-8 bg-white p-4 rounded-lg shadow">
            <div class="flex border-b">
                <button class="tab-btn px-4 py-2 font-medium text-purple-600 border-b-2 border-purple-600" data-tab="client">Клиентский вид</button>
                <button class="tab-btn px-4 py-2 font-medium text-gray-500 hover:text-purple-600" data-tab="admin">Параметры</button>
            </div>
        </div>

        <!-- Client View Tab -->
        <div id="clientTab" class="tab-content active fade-in">
            <!-- Header -->
            <div class="bg-white rounded-lg shadow-md overflow-hidden mb-6">
                <div class="bg-gradient-to-r from-purple-600 to-blue-500 p-6 text-white">
                    <div class="flex justify-between items-start">
                        <div>
                            <h1 class="text-2xl font-bold flex items-center">
                                <i class="fas fa-heart mr-2"></i>Vernost.Pro
                            </h1>
                            <p class="text-sm opacity-90 mt-1">Тест на верность - персональный отчёт</p>
                        </div>
                        <button id="exportPdf" class="bg-white text-purple-600 px-4 py-2 rounded-lg font-medium hover:bg-gray-100 transition flex items-center">
                            <i class="fas fa-file-pdf mr-2"></i>Экспорт в PDF
                        </button>
                    </div>
                    
                    <div class="mt-6 grid grid-cols-1 md:grid-cols-3 gap-4 text-sm">
                        <div>
                            <p class="font-medium">Дата отчёта:</p>
                            <p id="reportDate" class="font-light">28.08.2025</p>
                        </div>
                        <div>
                            <p class="font-medium">Номер анализа:</p>
                            <p id="reportNumber" class="font-light">№ В/П 01442-25</p>
                        </div>
                        <div>
                            <p class="font-medium">Клиент:</p>
                            <p id="clientInfo" class="font-light">+7 999 123-45-67, vk.com/id123456, @username</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Test Results -->
            <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                <h2 class="text-xl font-bold text-purple-700 mb-4 flex items-center">
                    <i class="fas fa-chart-pie mr-2"></i>Результат теста
                </h2>
                <div id="testResult" class="prose max-w-none">
                    <p>На основании проведённого анализа мы обнаружили несколько тревожных сигналов, которые могут указывать на неверность вашего партнёра. В ходе проверки выявлены:</p>
                    <ul class="list-disc pl-5">
                        <li>Регулярные удаления переписки в мессенджерах</li>
                        <li>Активность в социальных сетях в нехарактерное время</li>
                        <li>Контакты с подозрительными профилями</li>
                    </ul>
                    <p class="mt-3">Рекомендуем провести дополнительную проверку для уточнения информации.</p>
                </div>
            </div>

            <!-- Mini Check -->
            <div class="bg-gradient-to-r from-pink-50 to-purple-50 rounded-lg shadow-md p-6 mb-6 border border-pink-200">
                <h2 class="text-xl font-bold text-pink-700 mb-4 flex items-center">
                    <i class="fas fa-search-plus mr-2"></i>Мини-проверка на верность
                </h2>
                <p class="mb-4">Вы можете бесплатно проверить 2 интересующих вас аспекта из списка ниже:</p>
                
                <div id="servicesList" class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                    <!-- Services will be populated here -->
                </div>

                <div class="bg-white p-4 rounded-lg border border-pink-300 mb-4">
                    <p class="font-medium text-pink-700 mb-2">Как получить мини-проверку:</p>
                    <p class="mb-2">Напишите нам в ВК сообщение:</p>
                    <div class="bg-gray-100 p-3 rounded mb-3">
                        <code id="sampleMessage">Привет! Хочу мини-проверку: услуги №3,5</code>
                    </div>
                    <a href="https://vk.com/vernost_pro" target="_blank" class="inline-block bg-pink-600 hover:bg-pink-700 text-white font-bold py-3 px-6 rounded-lg transition duration-300 transform hover:scale-105 shadow-lg">
                        <i class="fas fa-paper-plane mr-2"></i>Нажми здесь, чтобы узнать правду сейчас
                    </a>
                </div>

                <div class="text-center text-sm text-gray-600 mt-4">
                    <p>Уже более <span class="font-bold">1 000</span> довольных клиентов узнали правду</p>
                </div>
            </div>

            <!-- Promo Code -->
            <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                <h2 class="text-xl font-bold text-purple-700 mb-4 flex items-center">
                    <i class="fas fa-tag mr-2"></i>Ваш промокод
                </h2>
                <div class="bg-purple-100 border border-purple-300 rounded-lg p-4 text-center">
                    <p class="text-sm text-purple-800 mb-1">Используйте этот код для скидки 15% на полную проверку:</p>
                    <p id="promoCode" class="text-2xl font-bold text-purple-600">PROMO-33123-25</p>
                </div>
            </div>

            <!-- Footer -->
            <div class="text-center text-sm text-gray-500 mt-8">
                <div class="mb-4">
                    <a href="https://vk.com/vernost_pro" target="_blank" class="text-purple-600 hover:underline mr-4"><i class="fab fa-vk mr-1"></i>Официальное сообщество</a>
                    <a href="https://vernost.pro" target="_blank" class="text-purple-600 hover:underline"><i class="fas fa-globe mr-1"></i>Официальный сайт</a>
                </div>
                <p class="mb-2">© All Rights Reserved. Vernost.Pro 2025</p>
                <p class="text-xs text-gray-400 max-w-lg mx-auto">Гарантии конфиденциальности: все данные обрабатываются анонимно и защищены современными методами шифрования. Мы не храним персональную информацию дольше необходимого срока и не передаём её третьим лицам.</p>
            </div>
        </div>

        <!-- Admin Parameters Tab -->
        <div id="adminTab" class="tab-content admin-only">
            <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                <h2 class="text-xl font-bold text-purple-700 mb-6 flex items-center">
                    <i class="fas fa-cogs mr-2"></i>Параметры отчёта
                </h2>
                
                <!-- Header Settings -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 border-b pb-2 flex items-center">
                        <i class="fas fa-heading mr-2 text-purple-600"></i>Шапка отчёта
                    </h3>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label for="adminReportDate" class="block text-sm font-medium text-gray-700 mb-1">
                                Дата отчёта <span class="text-gray-500">(например: 28.08.2025)</span>
                            </label>
                            <input type="text" id="adminReportDate" class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-purple-500 focus:border-purple-500" value="28.08.2025">
                            <p class="mt-1 text-xs text-gray-500">Введите дату предоставления отчёта или выберите из календаря</p>
                        </div>
                        
                        <div>
                            <label for="adminReportNumber" class="block text-sm font-medium text-gray-700 mb-1">
                                Номер анализа <span class="text-gray-500">(например: № В/П 01442-25)</span>
                            </label>
                            <input type="text" id="adminReportNumber" class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-purple-500 focus:border-purple-500" value="№ В/П 01442-25">
                            <p class="mt-1 text-xs text-gray-500">Укажите уникальный номер для отчёта, используйте формат: № В/П xxxxx-yy</p>
                        </div>
                        
                        <div class="md:col-span-2">
                            <label for="adminClientInfo" class="block text-sm font-medium text-gray-700 mb-1">
                                Данные клиента <span class="text-gray-500">(например: +7 999 123-45-67, vk.com/id123456, @username)</span>
                            </label>
                            <input type="text" id="adminClientInfo" class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-purple-500 focus:border-purple-500" value="+7 999 123-45-67, vk.com/id123456, @username">
                            <p class="mt-1 text-xs text-gray-500">Введите контактный номер (международный формат), ссылку на VK и Telegram username</p>
                        </div>
                    </div>
                </div>
                
                <!-- Test Result Settings -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 border-b pb-2 flex items-center">
                        <i class="fas fa-poll mr-2 text-purple-600"></i>Результат теста
                    </h3>
                    
                    <div>
                        <label for="resultTemplate" class="block text-sm font-medium text-gray-700 mb-1">
                            Шаблон результата
                        </label>
                        <select id="resultTemplate" class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-purple-500 focus:border-purple-500">
                            <option value="1">Вариант 1: Общие подозрения</option>
                            <option value="2">Вариант 2: Явные признаки</option>
                            <option value="3">Вариант 3: Критическая ситуация</option>
                            <option value="4">Вариант 4: Незначительные риски</option>
                            <option value="5">Вариант 5: Требуется дополнительная проверка</option>
                        </select>
                        <p class="mt-1 text-xs text-gray-500">Выберите один из шаблонных вариантов результата теста и отредактируйте его под ситуацию клиента</p>
                    </div>
                    
                    <div class="mt-4">
                        <label for="adminTestResult" class="block text-sm font-medium text-gray-700 mb-1">
                            Текст результата
                        </label>
                        <textarea id="adminTestResult" rows="8" class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-purple-500 focus:border-purple-500">На основании проведённого анализа мы обнаружили несколько тревожных сигналов, которые могут указывать на неверность вашего партнёра. В ходе проверки выявлены:

- Регулярные удаления переписки в мессенджерах
- Активность в социальных сетях в нехарактерное время
- Контакты с подозрительными профилями

Рекомендуем провести дополнительную проверку для уточнения информации.</textarea>
                        <p class="mt-1 text-xs text-gray-500">Для личных акцентов добавляйте детали без изменения общего тона</p>
                    </div>
                </div>
                
                <!-- Services Settings -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 border-b pb-2 flex items-center">
                        <i class="fas fa-list-ol mr-2 text-purple-600"></i>Услуги для мини-проверки
                    </h3>
                    
                    <div id="servicesContainer">
                        <!-- Services will be added here -->
                    </div>
                    
                    <button id="addServiceBtn" class="mt-2 bg-gray-200 hover:bg-gray-300 text-gray-800 py-1 px-3 rounded text-sm">
                        <i class="fas fa-plus mr-1"></i>Добавить услугу
                    </button>
                    <p class="mt-1 text-xs text-gray-500">Добавьте или отредактируйте услуги, учтите формат: номер + краткое наименование + описание</p>
                </div>
                
                <!-- Promo Code Settings -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 border-b pb-2 flex items-center">
                        <i class="fas fa-tag mr-2 text-purple-600"></i>Промокод
                    </h3>
                    
                    <div>
                        <label for="adminPromoCode" class="block text-sm font-medium text-gray-700 mb-1">
                            Промокод <span class="text-gray-500">(например: PROMO-33123-25)</span>
                        </label>
                        <input type="text" id="adminPromoCode" class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-purple-500 focus:border-purple-500" value="PROMO-33123-25">
                        <p class="mt-1 text-xs text-gray-500">Впишите индивидуальный промокод для клиента. Не повторяйте ранее используемые номера</p>
                    </div>
                </div>
                
                <!-- Message Template -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 border-b pb-2 flex items-center">
                        <i class="fas fa-comment-alt mr-2 text-purple-600"></i>Шаблон сообщения
                    </h3>
                    
                    <div>
                        <label for="adminSampleMessage" class="block text-sm font-medium text-gray-700 mb-1">
                            Пример сообщения <span class="text-gray-500">(например: Привет! Хочу мини-проверку: услуги №3,5)</span>
                        </label>
                        <input type="text" id="adminSampleMessage" class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-purple-500 focus:border-purple-500" value="Привет! Хочу мини-проверку: услуги №3,5">
                        <p class="mt-1 text-xs text-gray-500">Составьте понятный пример сообщения для клиента — чтобы он знал, как правильно обратиться</p>
                    </div>
                </div>
                
                <!-- Statistics -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 border-b pb-2 flex items-center">
                        <i class="fas fa-chart-line mr-2 text-purple-600"></i>Статистика
                    </h3>
                    
                    <div>
                        <label for="adminStatistics" class="block text-sm font-medium text-gray-700 mb-1">
                            Текст статистики <span class="text-gray-500">(например: Уже 1000+ довольных клиентов...)</span>
                        </label>
                        <input type="text" id="adminStatistics" class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-purple-500 focus:border-purple-500" value="Уже более 1 000 довольных клиентов узнали правду">
                        <p class="mt-1 text-xs text-gray-500">Обновляйте текст статистики по мере необходимости</p>
                    </div>
                </div>
                
                <!-- Save Button -->
                <div class="bg-gray-50 p-4 rounded-lg border border-gray-200">
                    <button id="saveSettings" class="w-full bg-purple-600 hover:bg-purple-700 text-white font-bold py-3 px-4 rounded-lg transition">
                        <i class="fas fa-save mr-2"></i>Сохранить все изменения
                    </button>
                    <p id="saveStatus" class="text-xs text-center mt-2 text-gray-500"></p>
                </div>
            </div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Initial services data
            const initialServices = [
                {id: 1, title: "Проверка скрытых аккаунтов", description: "Поиск скрытых профилей в соцсетях"},
                {id: 2, title: "Анализ переписки", description: "Проверка удалённых сообщений"},
                {id: 3, title: "Геолокация", description: "Проверка местоположения в ключевые моменты"},
                {id: 4, title: "Проверка звонков", description: "Анализ входящих/исходящих вызовов"},
                {id: 5, title: "Поиск знакомств", description: "Проверка аккаунтов на сайтах знакомств"}
            ];
            
            // State management
            const state = {
                reportDate: "28.08.2025",
                reportNumber: "№ В/П 01442-25",
                clientInfo: "+7 999 123-45-67, vk.com/id123456, @username",
                testResult: "На основании проведённого анализа мы обнаружили несколько тревожных сигналов, которые могут указывать на неверность вашего партнёра. В ходе проверки выявлены:\n\n- Регулярные удаления переписки в мессенджерах\n- Активность в социальных сетях в нехарактерное время\n- Контакты с подозрительными профилями\n\nРекомендуем провести дополнительную проверку для уточнения информации.",
                services: [...initialServices],
                promoCode: "PROMO-33123-25",
                sampleMessage: "Привет! Хочу мини-проверку: услуги №3,5",
                statistics: "Уже более 1 000 довольных клиентов узнали правду"
            };
            
            // DOM elements
            const elements = {
                // Client view
                reportDate: document.getElementById('reportDate'),
                reportNumber: document.getElementById('reportNumber'),
                clientInfo: document.getElementById('clientInfo'),
                testResult: document.getElementById('testResult'),
                servicesList: document.getElementById('servicesList'),
                promoCode: document.getElementById('promoCode'),
                sampleMessage: document.getElementById('sampleMessage'),
                
                // Admin view
                adminReportDate: document.getElementById('adminReportDate'),
                adminReportNumber: document.getElementById('adminReportNumber'),
                adminClientInfo: document.getElementById('adminClientInfo'),
                adminTestResult: document.getElementById('adminTestResult'),
                servicesContainer: document.getElementById('servicesContainer'),
                adminPromoCode: document.getElementById('adminPromoCode'),
                adminSampleMessage: document.getElementById('adminSampleMessage'),
                adminStatistics: document.getElementById('adminStatistics'),
                
                // Controls
                adminToggle: document.getElementById('adminToggle'),
                addServiceBtn: document.getElementById('addServiceBtn'),
                saveSettings: document.getElementById('saveSettings'),
                saveStatus: document.getElementById('saveStatus'),
                exportPdf: document.getElementById('exportPdf'),
                tabButtons: document.querySelectorAll('.tab-btn'),
                tabContents: {
                    client: document.getElementById('clientTab'),
                    admin: document.getElementById('adminTab')
                }
            };
            
            // Initialize the UI
            function initUI() {
                // Load state into client view
                updateClientView();
                
                // Load state into admin view
                updateAdminView();
                
                // Render services
                renderServices();
                renderAdminServices();
                
                // Set up event listeners
                setupEventListeners();
            }
            
            // Update client view with current state
            function updateClientView() {
                elements.reportDate.textContent = state.reportDate;
                elements.reportNumber.textContent = state.reportNumber;
                elements.clientInfo.textContent = state.clientInfo;
                elements.testResult.innerHTML = state.testResult.replace(/\n/g, '<br>').replace(/- (.*?)(?:\n|$)/g, '<li>$1</li>');
                elements.promoCode.textContent = state.promoCode;
                elements.sampleMessage.textContent = state.sampleMessage;
            }
            
            // Update admin view with current state
            function updateAdminView() {
                elements.adminReportDate.value = state.reportDate;
                elements.adminReportNumber.value = state.reportNumber;
                elements.adminClientInfo.value = state.clientInfo;
                elements.adminTestResult.value = state.testResult;
                elements.adminPromoCode.value = state.promoCode;
                elements.adminSampleMessage.value = state.sampleMessage;
                elements.adminStatistics.value = state.statistics;
            }
            
            // Render services in client view
            function renderServices() {
                elements.servicesList.innerHTML = '';
                
                state.services.forEach(service => {
                    const serviceElement = document.createElement('div');
                    serviceElement.className = 'bg-white p-4 rounded-lg border border-gray-200 hover:border-purple-300 transition';
                    serviceElement.innerHTML = `
                        <div class="flex items-start">
                            <div class="bg-purple-100 text-purple-800 rounded-full w-8 h-8 flex items-center justify-center mr-3 flex-shrink-0">
                                ${service.id}
                            </div>
                            <div>
                                <h3 class="font-medium text-gray-800">${service.title}</h3>
                                <p class="text-sm text-gray-600 mt-1">${service.description}</p>
                            </div>
                        </div>
                    `;
                    elements.servicesList.appendChild(serviceElement);
                });
            }
            
            // Render services in admin view
            function renderAdminServices() {
                elements.servicesContainer.innerHTML = '';
                
                state.services.forEach((service, index) => {
                    const serviceElement = document.createElement('div');
                    serviceElement.className = 'mb-4 p-4 border border-gray-200 rounded-lg bg-gray-50';
                    serviceElement.innerHTML = `
                        <div class="grid grid-cols-1 md:grid-cols-5 gap-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-1">№</label>
                                <input type="text" class="service-id w-full px-2 py-1 border border-gray-300 rounded" value="${service.id}" data-index="${index}">
                            </div>
                            <div class="md:col-span-2">
                                <label class="block text-sm font-medium text-gray-700 mb-1">Название</label>
                                <input type="text" class="service-title w-full px-2 py-1 border border-gray-300 rounded" value="${service.title}" data-index="${index}">
                            </div>
                            <div class="md:col-span-2">
                                <label class="block text-sm font-medium text-gray-700 mb-1">Описание</label>
                                <input type="text" class="service-desc w-full px-2 py-1 border border-gray-300 rounded" value="${service.description}" data-index="${index}">
                            </div>
                        </div>
                        <button class="remove-service mt-2 text-red-600 text-sm hover:text-red-800" data-index="${index}">
                            <i class="fas fa-trash-alt mr-1"></i>Удалить
                        </button>
                    `;
                    elements.servicesContainer.appendChild(serviceElement);
                });
                
                // Add event listeners to service inputs
                document.querySelectorAll('.service-id').forEach(input => {
                    input.addEventListener('change', handleServiceChange);
                });
                document.querySelectorAll('.service-title').forEach(input => {
                    input.addEventListener('change', handleServiceChange);
                });
                document.querySelectorAll('.service-desc').forEach(input => {
                    input.addEventListener('change', handleServiceChange);
                });
                
                // Add event listeners to remove buttons
                document.querySelectorAll('.remove-service').forEach(button => {
                    button.addEventListener('click', handleRemoveService);
                });
            }
            
            // Handle service changes in admin view
            function handleServiceChange(e) {
                const index = e.target.dataset.index;
                const field = e.target.classList.contains('service-id') ? 'id' : 
                             e.target.classList.contains('service-title') ? 'title' : 'description';
                
                state.services[index][field] = e.target.value;
                updateSampleMessage();
                highlightChange(e.target);
            }
            
            // Handle service removal
            function handleRemoveService(e) {
                const index = e.target.dataset.index;
                state.services.splice(index, 1);
                renderAdminServices();
                renderServices();
                updateSampleMessage();
            }
            
            // Update sample message based on services
            function updateSampleMessage() {
                if (state.services.length > 0) {
                    const exampleNumbers = state.services.length >= 2 ? 
                        `услуги №${state.services[0].id},${state.services[1].id}` : 
                        `услугу №${state.services[0].id}`;
                    
                    state.sampleMessage = `Привет! Хочу мини-проверку: ${exampleNumbers}`;
                    elements.adminSampleMessage.value = state.sampleMessage;
                    elements.sampleMessage.textContent = state.sampleMessage;
                }
            }
            
            // Highlight changed field
            function highlightChange(element) {
                element.classList.add('highlight');
                setTimeout(() => {
                    element.classList.remove('highlight');
                }, 1000);
            }
            
            // Set up event listeners
            function setupEventListeners() {
                // Admin toggle
                elements.adminToggle.addEventListener('click', function() {
                    document.body.classList.toggle('admin-mode');
                    document.body.classList.toggle('client-mode');
                    
                    if (document.body.classList.contains('admin-mode')) {
                        this.innerHTML = '<i class="fas fa-user mr-2"></i>Режим клиента';
                        switchTab('admin');
                    } else {
                        this.innerHTML = '<i class="fas fa-cog mr-2"></i>Режим админа';
                        switchTab('client');
                    }
                });
                
                // Tab switching
                elements.tabButtons.forEach(button => {
                    button.addEventListener('click', function() {
                        const tab = this.dataset.tab;
                        switchTab(tab);
                    });
                });
                
                // Save settings
                elements.saveSettings.addEventListener('click', function() {
                    // Update state from admin inputs
                    state.reportDate = elements.adminReportDate.value;
                    state.reportNumber = elements.adminReportNumber.value;
                    state.clientInfo = elements.adminClientInfo.value;
                    state.testResult = elements.adminTestResult.value;
                    state.promoCode = elements.adminPromoCode.value;
                    state.sampleMessage = elements.adminSampleMessage.value;
                    state.statistics = elements.adminStatistics.value;
                    
                    // Update client view
                    updateClientView();
                    
                    // Show save confirmation
                    elements.saveStatus.textContent = 'Изменения успешно сохранены!';
                    elements.saveStatus.className = 'text-xs text-center mt-2 text-green-600';
                    
                    setTimeout(() => {
                        elements.saveStatus.textContent = '';
                        elements.saveStatus.className = 'text-xs text-center mt-2 text-gray-500';
                    }, 3000);
                });
                
                // Admin input changes
                elements.adminReportDate.addEventListener('change', function() {
                    state.reportDate = this.value;
                    elements.reportDate.textContent = this.value;
                    highlightChange(this);
                });
                
                elements.adminReportNumber.addEventListener('change', function() {
                    state.reportNumber = this.value;
                    elements.reportNumber.textContent = this.value;
                    highlightChange(this);
                });
                
                elements.adminClientInfo.addEventListener('change', function() {
                    state.clientInfo = this.value;
                    elements.clientInfo.textContent = this.value;
                    highlightChange(this);
                });
                
                elements.adminTestResult.addEventListener('change', function() {
                    state.testResult = this.value;
                    elements.testResult.innerHTML = this.value.replace(/\n/g, '<br>').replace(/- (.*?)(?:\n|$)/g, '<li>$1</li>');
                    highlightChange(this);
                });
                
                elements.adminPromoCode.addEventListener('change', function() {
                    state.promoCode = this.value;
                    elements.promoCode.textContent = this.value;
                    highlightChange(this);
                });
                
                elements.adminSampleMessage.addEventListener('change', function() {
                    state.sampleMessage = this.value;
                    elements.sampleMessage.textContent = this.value;
                    highlightChange(this);
                });
                
                elements.adminStatistics.addEventListener('change', function() {
                    state.statistics = this.value;
                    highlightChange(this);
                });
                
                // Add new service
                elements.addServiceBtn.addEventListener('click', function() {
                    const newId = state.services.length > 0 ? 
                        Math.max(...state.services.map(s => parseInt(s.id))) + 1 : 1;
                    
                    state.services.push({
                        id: newId.toString(),
                        title: "Новая услуга",
                        description: "Описание услуги"
                    });
                    
                    renderAdminServices();
                    renderServices();
                    updateSampleMessage();
                });
                
                // Export to PDF (simulated)
                elements.exportPdf.addEventListener('click', function() {
                    alert('Функция экспорта в PDF будет реализована в полной версии системы. Сейчас вы можете использовать сочетание клавиш Ctrl+P для печати страницы.');
                });
            }
            
            // Switch between tabs
            function switchTab(tabName) {
                // Update tab buttons
                elements.tabButtons.forEach(button => {
                    if (button.dataset.tab === tabName) {
                        button.classList.add('text-purple-600', 'border-purple-600');
                        button.classList.remove('text-gray-500', 'hover:text-purple-600');
                    } else {
                        button.classList.remove('text-purple-600', 'border-purple-600');
                        button.classList.add('text-gray-500', 'hover:text-purple-600');
                    }
                });
                
                // Update tab content
                for (const tab in elements.tabContents) {
                    if (tab === tabName) {
                        elements.tabContents[tab].classList.add('active');
                        setTimeout(() => {
                            elements.tabContents[tab].classList.add('fade-in');
                        }, 10);
                    } else {
                        elements.tabContents[tab].classList.remove('active', 'fade-in');
                    }
                }
            }
            
            // Initialize the application
            initUI();
        });
    </script>
</body>
</html>
