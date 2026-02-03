import React, { useState, useEffect } from 'react';
import { 
  Instagram, 
  Youtube, 
  Twitter, 
  Video, 
  ShoppingCart, 
  User, 
  CreditCard, 
  TrendingUp, 
  CheckCircle, 
  Clock, 
  LogOut, 
  Menu, 
  X,
  Zap,
  Shield,
  Heart,
  Users,
  Sparkles,
  MessageSquare,
  Wand2,
  Lightbulb
} from 'lucide-react';

// --- Gemini API Logic ---
const apiKey = ""; // يتم توفيره من البيئة تلقائياً

const callGemini = async (prompt, systemPrompt = "") => {
  const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
  
  const payload = {
    contents: [{ parts: [{ text: prompt }] }],
    systemInstruction: { parts: [{ text: systemPrompt }] }
  };

  for (let i = 0; i < 5; i++) {
    try {
      const response = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      if (!response.ok) throw new Error('API Error');
      const result = await response.json();
      return result.candidates?.[0]?.content?.parts?.[0]?.text;
    } catch (e) {
      const delay = Math.pow(2, i) * 1000;
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  return "عذراً، حدث خطأ في الاتصال بالذكاء الاصطناعي. حاول مرة أخرى.";
};

// --- Mock Data: الخدمات ---
const SERVICES = [
  { id: 1, platform: 'instagram', name: 'متابعين انستجرام (جودة عالية)', pricePer1k: 5.00, icon: <Instagram className="w-5 h-5" />, min: 100, max: 10000 },
  { id: 2, platform: 'instagram', name: 'لايكات انستجرام (سريع)', pricePer1k: 1.50, icon: <Heart className="w-5 h-5" />, min: 50, max: 5000 },
  { id: 3, platform: 'tiktok', name: 'متابعين تيك توك', pricePer1k: 8.00, icon: <Video className="w-5 h-5" />, min: 100, max: 5000 },
  { id: 4, platform: 'tiktok', name: 'مشاهدات تيك توك', pricePer1k: 0.10, icon: <Zap className="w-5 h-5" />, min: 1000, max: 1000000 },
  { id: 5, platform: 'youtube', name: 'مشتركين يوتيوب', pricePer1k: 30.00, icon: <Youtube className="w-5 h-5" />, min: 100, max: 2000 },
  { id: 6, platform: 'twitter', name: 'متابعين تويتر / X', pricePer1k: 12.00, icon: <Twitter className="w-5 h-5" />, min: 100, max: 5000 },
];

// --- Main Component ---
export default function App() {
  const [view, setView] = useState('home'); 
  const [user, setUser] = useState(null);
  const [balance, setBalance] = useState(50.00);
  const [orders, setOrders] = useState([
    { id: 101, service: 'متابعين انستجرام', quantity: 1000, cost: 5.00, status: 'completed', date: '2023-10-01' },
  ]);
  const [selectedService, setSelectedService] = useState(null);
  const [notification, setNotification] = useState(null);
  const [isMenuOpen, setIsMenuOpen] = useState(false);
  
  // AI States
  const [aiLoading, setAiLoading] = useState(false);
  const [aiResult, setAiResult] = useState("");
  const [aiInput, setAiInput] = useState("");

  const showNotification = (msg, type = 'success') => {
    setNotification({ msg, type });
    setTimeout(() => setNotification(null), 3000);
  };

  const handleLogin = (e) => {
    e.preventDefault();
    setUser({ name: 'مستخدم جديد', email: 'user@demo.com' });
    setView('home');
    showNotification('تم تسجيل الدخول بنجاح');
  };

  const handleLogout = () => {
    setUser(null);
    setView('home');
    showNotification('تم تسجيل الخروج', 'info');
  };

  const placeOrder = (service, quantity, link) => {
    const cost = (service.pricePer1k * quantity) / 1000;
    if (balance < cost) {
      showNotification('عفواً، رصيدك غير كافي لإتمام الطلب', 'error');
      return;
    }
    setBalance(prev => prev - cost);
    const newOrder = {
      id: Math.floor(Math.random() * 10000),
      service: service.name,
      quantity,
      cost,
      status: 'pending',
      date: new Date().toLocaleDateString('ar-EG'),
      link
    };
    setOrders([newOrder, ...orders]);
    setView('dashboard');
    showNotification('تم استلام طلبك بنجاح!');
    setSelectedService(null);
  };

  // --- AI Features Functions ---
  const generateAIIdeas = async () => {
    if (!aiInput) return;
    setAiLoading(true);
    const systemPrompt = "أنت خبير في وسائل التواصل الاجتماعي. قدم 5 أفكار إبداعية للمحتوى بناءً على مدخلات المستخدم باللغة العربية. اجعل النص جذاباً ومنظماً.";
    const result = await callGemini(`أريد أفكار محتوى لـ: ${aiInput}`, systemPrompt);
    setAiResult(result);
    setAiLoading(false);
  };

  const analyzeAccount = async () => {
    if (!aiInput) return;
    setAiLoading(true);
    const systemPrompt = "أنت خبير سيو ونمو حسابات. قم بتحليل الرابط أو الوصف المقدم وقدم 3 نصائح لتحسين التفاعل وزيادة المتابعين حقيقياً.";
    const result = await callGemini(`حلل هذا الحساب/المجال: ${aiInput}`, systemPrompt);
    setAiResult(result);
    setAiLoading(false);
  };

  // --- Components ---

  const Navbar = () => (
    <nav className="bg-white shadow-sm sticky top-0 z-50 border-b border-gray-100">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex justify-between h-16 items-center">
          <div className="flex items-center cursor-pointer" onClick={() => setView('home')}>
            <div className="bg-indigo-600 p-2 rounded-lg ml-2">
              <TrendingUp className="text-white w-6 h-6" />
            </div>
            <span className="text-2xl font-bold text-gray-800">بوست<span className="text-indigo-600">ماستر</span></span>
          </div>

          <div className="hidden md:flex items-center space-x-4 space-x-reverse">
            <button onClick={() => setView('home')} className={`px-3 py-2 rounded-md text-sm font-medium ${view === 'home' ? 'text-indigo-600 bg-indigo-50' : 'text-gray-600 hover:text-indigo-600'}`}>الرئيسية</button>
            <button onClick={() => setView('services')} className={`px-3 py-2 rounded-md text-sm font-medium ${view === 'services' ? 'text-indigo-600 bg-indigo-50' : 'text-gray-600 hover:text-indigo-600'}`}>الخدمات</button>
            <button onClick={() => setView('ai-tools')} className={`px-3 py-2 rounded-md text-sm font-medium flex items-center gap-1 ${view === 'ai-tools' ? 'text-purple-600 bg-purple-50' : 'text-gray-600 hover:text-purple-600'}`}>
              <Sparkles size={16} /> أدوات الذكاء الاصطناعي
            </button>
            {user && (
              <button onClick={() => setView('dashboard')} className={`px-3 py-2 rounded-md text-sm font-medium ${view === 'dashboard' ? 'text-indigo-600 bg-indigo-50' : 'text-gray-600 hover:text-indigo-600'}`}>لوحة التحكم</button>
            )}
          </div>

          <div className="hidden md:flex items-center space-x-4 space-x-reverse">
            {user ? (
              <>
                <div className="flex items-center bg-gray-100 px-3 py-1 rounded-full ml-3">
                  <span className="text-sm font-bold text-green-600">${balance.toFixed(2)}</span>
                </div>
                <button onClick={handleLogout} className="text-gray-500 hover:text-red-500 flex items-center gap-1 text-sm">
                  <LogOut size={16} /> خروج
                </button>
              </>
            ) : (
              <button onClick={() => setView('login')} className="bg-indigo-600 text-white px-5 py-2 rounded-full text-sm font-medium hover:bg-indigo-700 transition">
                تسجيل الدخول
              </button>
            )}
          </div>

          <div className="md:hidden flex items-center">
            <button onClick={() => setIsMenuOpen(!isMenuOpen)} className="text-gray-600">
              {isMenuOpen ? <X size={24} /> : <Menu size={24} />}
            </button>
          </div>
        </div>
      </div>
    </nav>
  );

  const AIToolsPage = () => (
    <div className="max-w-4xl mx-auto py-12 px-4">
      <div className="text-center mb-10">
        <h2 className="text-3xl font-extrabold text-gray-900 flex items-center justify-center gap-2">
           مساعد النمو الذكي ✨
        </h2>
        <p className="text-gray-600 mt-2">استخدم الذكاء الاصطناعي لتحسين جودة محتواك وحساباتك قبل طلب الخدمات.</p>
      </div>

      <div className="bg-white rounded-2xl shadow-xl p-6 md:p-10 border border-purple-100 overflow-hidden relative">
        <div className="absolute top-0 right-0 w-32 h-32 bg-purple-50 rounded-full -mr-16 -mt-16 opacity-50"></div>
        
        <div className="relative z-10 space-y-6">
          <div>
            <label className="block text-sm font-bold text-gray-700 mb-2">أدخل رابط حسابك أو تخصصك (مثلاً: طبخ، تقنية، تجارة)</label>
            <textarea 
              value={aiInput}
              onChange={(e) => setAiInput(e.target.value)}
              placeholder="اكتب هنا لتبدأ السحر..."
              className="w-full p-4 border border-gray-200 rounded-xl focus:ring-2 focus:ring-purple-500 h-32 transition outline-none"
            />
          </div>

          <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <button 
              onClick={generateAIIdeas}
              disabled={aiLoading}
              className="flex items-center justify-center gap-2 bg-purple-600 text-white py-3 px-6 rounded-xl hover:bg-purple-700 transition disabled:opacity-50"
            >
              {aiLoading ? "جاري التفكير..." : <><Wand2 size={18} /> ✨ توليد أفكار محتوى</>}
            </button>
            <button 
              onClick={analyzeAccount}
              disabled={aiLoading}
              className="flex items-center justify-center gap-2 bg-white border-2 border-purple-600 text-purple-600 py-3 px-6 rounded-xl hover:bg-purple-50 transition disabled:opacity-50"
            >
              {aiLoading ? "جاري التحليل..." : <><Lightbulb size={18} /> ✨ تحليل الحساب</>}
            </button>
          </div>

          {aiResult && (
            <div className="mt-8 p-6 bg-purple-50 rounded-2xl border border-purple-100 animate-in fade-in slide-in-from-bottom-4 duration-500">
              <h3 className="font-bold text-purple-900 mb-3 flex items-center gap-2">
                <Sparkles size={18} /> النتيجة:
              </h3>
              <div className="text-gray-700 leading-relaxed whitespace-pre-wrap">
                {aiResult}
              </div>
              <button 
                onClick={() => setAiResult("")}
                className="mt-4 text-xs text-purple-400 hover:text-purple-600"
              >
                مسح النتيجة
              </button>
            </div>
          )}
        </div>
      </div>
    </div>
  );

  const Hero = () => (
    <div className="bg-gradient-to-br from-indigo-900 to-indigo-700 text-white py-20 px-4 text-center relative overflow-hidden">
      <div className="max-w-3xl mx-auto relative z-10">
        <div className="inline-flex items-center bg-white/10 px-4 py-1 rounded-full text-xs font-bold mb-6 border border-white/20">
          <Sparkles size={14} className="ml-1" /> جديد: أضفنا الذكاء الاصطناعي لنمو أسرع
        </div>
        <h1 className="text-4xl md:text-6xl font-extrabold mb-6 leading-tight">أسرع طريقة لنمو حساباتك</h1>
        <p className="text-xl md:text-2xl text-indigo-100 mb-8 font-light">خدمات حقيقية + تحليلات ذكية بلمسة زر واحدة.</p>
        <div className="flex flex-col sm:flex-row justify-center gap-4">
          <button onClick={() => setView('services')} className="bg-white text-indigo-700 px-8 py-4 rounded-full font-bold text-lg shadow-lg">تصفح الخدمات</button>
          <button onClick={() => setView('ai-tools')} className="bg-purple-500 text-white px-8 py-4 rounded-full font-bold text-lg shadow-lg flex items-center justify-center gap-2 hover:bg-purple-600">
            <Sparkles size={20} /> جرب المساعد الذكي
          </button>
        </div>
      </div>
    </div>
  );

  return (
    <div className="min-h-screen bg-gray-50 font-sans flex flex-col" dir="rtl">
      <Navbar />

      {notification && (
        <div className={`fixed top-20 left-1/2 transform -translate-x-1/2 z-50 px-6 py-3 rounded-lg shadow-lg text-white font-medium ${
            notification.type === 'error' ? 'bg-red-500' : 'bg-green-500'
        }`}>
            {notification.msg}
        </div>
      )}

      <main className="flex-grow">
        {view === 'home' && <Hero />}
        {view === 'services' && (
            <div className="max-w-7xl mx-auto px-4 py-12">
               <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
                    {SERVICES.map(s => (
                        <div key={s.id} className="bg-white p-6 rounded-xl shadow-sm border border-gray-100 group hover:shadow-md transition">
                            <div className="flex justify-between items-start mb-4">
                                <div className="p-3 bg-indigo-50 text-indigo-600 rounded-lg">{s.icon}</div>
                                <span className="text-xs font-bold text-green-600">${s.pricePer1k}/1k</span>
                            </div>
                            <h3 className="font-bold text-gray-800 mb-2">{s.name}</h3>
                            <button 
                                onClick={() => { setSelectedService(s); setView('order'); }}
                                className="w-full mt-4 bg-gray-50 py-2 rounded-lg group-hover:bg-indigo-600 group-hover:text-white transition"
                            >
                                اطلب الآن
                            </button>
                        </div>
                    ))}
                </div>
            </div>
        )}
        {view === 'ai-tools' && <AIToolsPage />}
        {view === 'order' && selectedService && (
            <div className="max-w-xl mx-auto py-12 px-4">
                <div className="bg-white p-8 rounded-2xl shadow-lg border border-gray-100">
                    <h2 className="text-xl font-bold mb-6">تأكيد طلب {selectedService.name}</h2>
                    <input type="text" placeholder="الرابط" className="w-full p-4 border rounded-xl mb-4" id="orderLink" />
                    <input type="number" defaultValue={selectedService.min} className="w-full p-4 border rounded-xl mb-4" id="orderQty" />
                    <button 
                        onClick={() => {
                            const link = document.getElementById('orderLink').value;
                            const qty = document.getElementById('orderQty').value;
                            placeOrder(selectedService, qty, link);
                        }}
                        className="w-full bg-indigo-600 text-white py-4 rounded-xl font-bold"
                    >
                        تأكيد والدفع
                    </button>
                </div>
            </div>
        )}
        {view === 'dashboard' && (
            <div className="max-w-7xl mx-auto px-4 py-12">
                <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
                    <div className="bg-indigo-600 text-white p-8 rounded-2xl shadow-lg">
                        <p className="opacity-80">الرصيد</p>
                        <h3 className="text-3xl font-bold">${balance.toFixed(2)}</h3>
                    </div>
                </div>
                <div className="bg-white rounded-2xl shadow-sm border overflow-hidden">
                    <table className="w-full text-right">
                        <thead className="bg-gray-50">
                            <tr>
                                <th className="p-4">الخدمة</th>
                                <th className="p-4">الحالة</th>
                            </tr>
                        </thead>
                        <tbody>
                            {orders.map(o => (
                                <tr key={o.id} className="border-t">
                                    <td className="p-4">{o.service}</td>
                                    <td className="p-4 text-green-600 font-bold">{o.status}</td>
                                </tr>
                            ))}
                        </tbody>
                    </table>
                </div>
            </div>
        )}
        {view === 'login' && (
            <div className="max-w-md mx-auto py-24 px-4 text-center">
                <h2 className="text-2xl font-bold mb-4">أهلاً بك مجدداً</h2>
                <button onClick={handleLogin} className="w-full bg-indigo-600 text-white py-4 rounded-xl font-bold">تسجيل دخول سريع</button>
            </div>
        )}
      </main>

      <footer className="bg-gray-900 text-gray-400 py-10 text-center border-t border-gray-800">
        <p>&copy; {new Date().getFullYear()} بوست ماستر - القوة للنمو ✨</p>
      </footer>
    </div>
  );
}
