# BMA Programming Language

> **الدستور الرسمي للغة وقواعدها المرجعية**  
> الإصدار **3.3.0** — تطبيق مبني بلغة **C11** باستخدام **GCC/MinGW**


---

| المعلومة | التفاصيل |
|---|---|
| الإصدار | `3.3.0` (C Implementation) |
| السنة | `2026` |
| المؤلف | Boutelis Mohamed El Amine |
| معنى BMA | Boutelis Mohamed El Amine |
| المترجم | `bma.exe` — GCC/MinGW |
| امتدادات الملفات | `.bma` للبرامج، و`.bmalib` للمكتبات |
| الترميز | UTF-8 |
| المنصات | Windows (الرئيسية)، وLinux/macOS (دعم جزئي) |

---


---

## جدول المحتويات

| الباب | الموضوع |
|---:|---|
| 1 | [التعريف والفلسفة](#1-التعريف-والفلسفة) |
| 2 | [البنية العامة للملف](#2-البنية-العامة-للملف) |
| 3 | [الكلمات المحجوزة](#3-الكلمات-المحجوزة) |
| 4 | [نظام الأنواع](#4-نظام-الأنواع) |
| 5 | [المتغيرات](#5-المتغيرات) |
| 6 | [التعبيرات والعوامل](#6-التعبيرات) |
| 7 | [التحكم في التدفق](#7-التحكم-في-التدفق) |
| 8 | [الدوال](#8-الدوال-النمط-الباسكالي) |
| 9 | [المصفوفات](#9-المصفوفات) |
| 10 | [الإدخال والإخراج](#10-الإدخال-والإخراج) |
| 11 | [المكتبات](#11-المكتبات-bmalib) |
| 12 | [FFI واستدعاء DLL](#12-ffi-استدعاء-dll) |
| 13 | [البرمجة كائنية التوجه OOP](#13-oop-الكامل-جديد-في-33) |
| 14 | [واجهات BMA_vcl الرسومية](#14-bma_vcl-واجهات-رسومية) |
| 15 | [المكتبة القياسية](#15-المكتبة-القياسية) |
| 16 | [أمثلة كاملة](#16-أمثلة-كاملة) |
| 17 | [القواعد الذهبية](#17-القواعد-الذهبية) |
| 18 | [القيود الحالية](#18-القيود-الحالية) |
| 19 | [البناء والتثبيت](#19-البناء-والتثبيت) |
| 20 | [الخاتمة ومعلومات الإصدار](#20-الخاتمة) |

---


---

## الباب الأول: التعريف والفلسفة

### 1.1 ما هي BMA؟
لغة برمجة عالية المستوى، عربية-لاتينية، صُممت لتكون:
- بسيطة كنحو Python
- قوية كنظام أنواع Delphi
- كاملة الدعم لـ OOP (وراثة، تغليف، تعددية)
- قابلة للتوسع عبر `.bmalib` و FFI
- مستقلة عن بيئة التطوير (C + GCC فقط)

### 1.2 التغييرات عن النسخة السابقة (Delphi)

| الميزة | النسخة القديمة | النسخة الحالية (3.3) |
|---|---|---|
| التنفيذ | Delphi/Pascal | **C11 + GCC** |
| OOP | ❌ غير مدعوم | ✅ **كامل** (وراثة، private، protected، static، super) |
| نمط استدعاء الدوال | أقواس إلزامية | **باسكالي** (بلا أقواس للدوال بلا معاملات) |
| نوع الإرجاع | إلزامي | **اختياري** (void تلقائي) |
| `.bmalib` | native فقط | **native + function + extern** |
| GUI | غير موجود | **BMA_vcl** (Win32 wrapper) |
| HTTP/JSON | عبر مكتبات | **مدمج في natives.c** (libcurl + cJSON) |

### 1.3 الرؤية
لغة كاملة تدعم:
- تطبيقات سطح المكتب (VCL)
- تطبيقات الويب (HTTP/JSON)
- FFI لـ Win32 وكل DLL
- OOP كامل بمستوى C++/Java

---

## الباب الثاني: البنية العامة للملف

### 2.1 بنية ملف `.bma` (مرن الترتيب)
BMA_Pro : program_name . ← إلزامي (يبدأ به الملف)
library : lib1 , lib2 . ← اختياري
extern_lib : 'user32.dll' . ← اختياري (FFI)
extern : ... ← اختياري (FFI)
class : ClassName . ← اختياري (يُقبل بأي ترتيب)
...
end_class .
const : PI = 3.14159 . ← اختياري
variable : a = integer . ← اختياري
function : name ( p = type ) . ← اختياري
...
end_func .
code : ← إلزامي (الكتلة الرئيسية)
...
end .


**ملاحظة مهمة**: بخلاف النسخة القديمة، **الترتيب مرن** — يمكن أن تأتي `class` أو `variable` أو `function` بأي ترتيب بعد `BMA_Pro`. ما يهم أن تنتهي بـ `code: ... end .`

### 2.2 بنية ملف `.bmalib` (مكتبة)
BMA_Lib : library_name .
extern_lib : 'user32.dll' .
extern : my_msg ( h = integer , t = string ) return integer from 'MessageBoxA' stdcall .
native : sqrt ( x = real ) return real .
function : helper ( x = integer ) return integer .
return x * 2 .
end_func .
end_lib .


- **`native:`** — تصريح دالة مدمجة في `bma.exe`
- **`extern:`** — استدعاء DLL حقيقي عبر FFI
- **`function:`** — دالة BMA خالصة
- **`end_lib .`** — خاتمة إلزامية (جديد في 3.3)

### 2.3 التعليقات

```bma
// تعليق سطر واحد
/* تعليق
   متعدد الأسطر */

---

## 3. الكلمات المحجوزة


### 3.1 بنية البرنامج

BMA_Pro      رأس البرنامج
BMA_Lib      رأس المكتبة
library      قسم المكتبات
variable     قسم المتغيرات
const        قسم الثوابت
class        تعريف فئة
end_class    نهاية الفئة
code         كتلة الكود
end          نهاية الكتلة
end_if       نهاية if
end_while    نهاية while
end_for      نهاية for
end_func     نهاية function
end_lib      نهاية المكتبة (جديد 3.3)

### 3.2 OOP

class / end_class / extends
private   / protected
static    / function
super     / self / this

### 3.3 التحكم

if / then / else
while / do
for / to / step
break / continue / return

### 3.4 الدوال والتصريحات

function     تعريف دالة
native       دالة مدمجة في المترجم
extern       دالة خارجية عبر FFI
extern_lib   تعريف مكتبة DLL
from         اسم الدالة الحقيقي في DLL

### 3.5 اتفاقيات الاستدعاء (FFI)

stdcall      لـ Windows API (افتراضي)
cdecl        لـ مكتبات C

### 3.6 المنطق

and / or / not / true / false

### 3.7 I/O

write / writeline / read / readLine

### 3.8 الأنواع

integer / real / string / boolean / void
pointer  (FFI)

### 3.9 العوامل

mod / div
قاعدة: كل الكلمات lowercase وحساسة لحالة الأحرف.


---

## 4. نظام الأنواع


### 4.1 الأنواع الأساسية

| النوع | القيم | القيمة الافتراضية |
|---|---|---|
| `integer` | أعداد صحيحة 64-bit | `0` |
| `real` | أعداد عشرية 64-bit | `0.0` |
| `string` | نصوص UTF-8 | `''` |
| `boolean` | `true` / `false` | `false` |
| `void` | لا قيمة | — |
| `pointer` | مؤشر خام (FFI فقط) | `0` |

### 4.2 التحويلات

من	إلى	تلقائي؟
integer	real	✅ نعم
real	integer	❌ استخدم floor/ceil/round
integer	string	✅ عبر + (دمج)
string	integer	❌ استخدم to_int

### 4.3 المصفوفات


variable : arr = integer[10] .     // بحجم ثابت
arr = [10, 20, 30] .                // بحرفية (تحدد الحجم)
n = length(arr) .                   // الحجم
x = arr[0] .                        // الفهرس 0
المصفوفات تمرر بالمرجع للدوال.


---

## 5. المتغيرات


### 5.1 الإعلان العام


variable : x = integer , y = real , name = string , flag = boolean .

### 5.2 المتغيرات المحلية


function : compute ( a = integer ) return integer .
    variable : result = integer , temp = real .
    result = a * 2 .
    return result .
end_func .

### 5.3 الثوابت


const : PI = 3.14159 , E = 2.71828 , MAX = 100 .
محاولة تعديل ثابت → خطأ وقت التنفيذ.


### 5.4 النطاقات

Global: معلنة في variable قبل code

Local: داخل دالة

الرؤية: الدالة ترى المحلية أولاً ثم العامة


---

## 6. التعبيرات


### 6.1 أسبقية العوامل (من الأعلى للأدنى)

1. ( )                تجميع
2. -expr              سالب أحادي
3. * / div mod        ضرب/قسمة
4. + -                جمع/طرح
5. < > <= >=          مقارنة
6. == <>              مساواة
7. not                نفي
8. and                و
9. or                 أو

### 6.2 الحساب

2 + 3          = 5       (integer)
2 + 3.5        = 5.5     (real)
10 - 4         = 6
3 * 4          = 12
10 / 4         = 2.5     (real دائمًا)
10 div 3       = 3       (قسمة صحيحة)
10 mod 3       = 1       (باقي)

### 6.3 المقارنة

5 == 5         = true
5 <> 3         = true    (لا تستخدم !=)
'abc' == 'abc' = true
'abc' < 'def'  = true

### 6.4 المنطق

true and false = false
true or false  = true
not true       = false

### 6.5 دمج النصوص


'Hello' + ' ' + 'World'         // 'Hello World'
'count: ' + 5                    // 'count: 5' (تلقائي)

---

## 7. التحكم في التدفق


### 7.1 if


if cond then
    ...
else
    ...
end_if .

### 7.2 while


while cond do
    ...
end_while .

### 7.3 for (يعرّف متغيره تلقائياً)


for i = 1 to 5 do
    writeline(i) .
end_for .

for i = 10 to 1 step -1 do
    ...
end_for .
ملاحظة (3.3): i لا يحتاج إعلاناً مسبقاً — يُعرَّف تلقائياً كـ integer.


### 7.4 break / continue / return


for i = 1 to 10 do
    if i == 5 then break . end_if .
    if i mod 2 == 0 then continue . end_if .
    writeline(i) .
end_for .

---

## 8. الدوال (النمط الباسكالي)


### 8.1 التعريف — نوع الإرجاع اختياري


// دالة void بلا معاملات (نمط باسكال)
function : banner .
    writeline('=========') .
end_func .

// دالة void بمعاملات
function : greet ( name = string ) .
    writeline('Hello, ' + name) .
end_func .

// دالة تُرجع قيمة
function : add ( a = integer , b = integer ) return integer .
    return a + b .
end_func .

### 8.2 الاستدعاء — بلا أقواس للدوال بلا معاملات


code :
    banner .                        // بلا أقواس (باسكالي) — جديد 3.3
    banner() .                      // يعمل أيضاً (توافق)
    greet('Ahmed') .                // معاملات: أقواس إلزامية
    writeline(add(3, 4)) .          // داخل تعبير
end .
قاعدة الأسبقية: عند كتابة اسم مجرد banner:

إن كان متغيراً → يُرجع قيمته

إن كان دالة بلا معاملات → تُستدعى

إن كان دالة بمعاملات → خطأ واضح

غير موجود → خطأ


### 8.3 الاستدعاء الذاتي


function : factorial ( n = integer ) return integer .
    if n <= 1 then return 1 . end_if .
    return n * factorial(n - 1) .
end_func .

### 8.4 دالة ترجع string


function : build_msg ( name = string ) return string .
    return 'Hello, ' + name + '!' .
end_func .

code :
    write(build_msg('Sara')) .      // Hello, Sara!
end .

---

## 9. المصفوفات


### 9.1 الإعلان


variable : a = integer[10] , names = string[5] .

### 9.2 الحرفيات


a = [10, 20, 30] .
names = ['Ali', 'Sara', 'Ahmed'] .
arr = [] .                          // مصفوفة فارغة

### 9.3 الفهرسة (0-based)


x = a[0] .                          // الأول
a[2] = 100 .                        // تعديل
n = length(a) .                     // الحجم

### 9.4 المرور للدوال (بالمرجع)


function : sum ( arr = integer ) return integer .
    variable : i = integer , total = integer .
    total = 0 .
    for i = 0 to length(arr) - 1 do
        total = total + arr[i] .
    end_for .
    return total .
end_func .

---

## 10. الإدخال والإخراج


### 10.1 الطباعة


writeline('Hello') .                // Hello + سطر جديد
writeline('Name: ', name) .         // معاملات متعددة
write('No newline') .               // بدون سطر جديد

### 10.2 القراءة


variable : name = string , age = integer .

code :
    write('Enter name: ') .
    read(name) .
    write('Enter age: ') .
    read(age) .
end .

### 10.3 الملفات


content = read_file('data.txt') .
write_file('out.txt', 'Hello') .
append_file('out.txt', ' More') .
if file_exists('out.txt') then ... end_if .
delete_file('out.txt') .

---

## 11. المكتبات .bmalib


### 11.1 الفرق بين native و function و extern

النوع	التنفيذ	مثال
native:	كود C مدمج في bma.exe	native : sqrt ( x = real ) return real .
function:	كود BMA خالص	function : helper ( x = integer ) return integer .
extern:	استدعاء DLL عبر FFI	extern : msg(...) return integer from 'MessageBoxA' stdcall .

### 11.2 تحميل مكتبة


BMA_Pro : demo .
library : math , strings , io .
code :
    writeline('sqrt(16) = ' + sqrt(16)) .
end .
البحث:

<exe_dir>/library/NAME.bmalib

<exe_dir>/../library/NAME.bmalib

library/NAME.bmalib (المجلد الحالي)

NAME.bmalib


### 11.3 إنشاء مكتبة

ملف library/mylib.bmalib:


BMA_Lib : mylib .
native : my_sqrt ( x = real ) return real .
function : double ( x = integer ) return integer .
    return x * 2 .
end_func .
end_lib .
استخدام:


BMA_Pro : demo .
library : mylib .
code :
    writeline(double(5)) .
end .

---

## 12. FFI (استدعاء DLL)


### 12.1 الإعلان


extern_lib : 'user32.dll' .

extern : msg ( h = integer , t = string , c = string , f = integer )
         return integer from 'MessageBoxA' stdcall .
from — الاسم الحقيقي في DLL

stdcall / cdecl — اتفاقية الاستدعاء


### 12.2 مثال عملي


BMA_Pro : ffi_demo .
extern_lib : 'kernel32.dll' .
extern : get_ticks () return integer from 'GetTickCount' stdcall .
extern_lib : 'msvcrt.dll' .
extern : c_malloc ( size = integer ) return pointer from 'malloc' cdecl .
extern : c_free ( ptr = pointer ) return void from 'free' cdecl .

variable : ptr = pointer , ticks = integer .

code :
    ticks = get_ticks() .
    writeline('[1] GetTickCount = ' + ticks) .
    ptr = c_malloc(1024) .
    if ptr <> 0 then
        writeline('[2] malloc = OK') .
        c_free(ptr) .
    end_if .
end .

### 12.3 الأنواع المدعومة في FFI

BMA	C/Windows	ملاحظة
integer	int, DWORD, int64	64-bit
boolean	BOOL	0/1
string	char*	ANSI
pointer	void*	مؤشر خام
void	void	لا قيمة

### 12.4 القيود

8 معاملات كحد أقصى لكل extern

real/double غير مدعوم كمعامل أو إرجاع (يستخدم xmm registers)

struct غير مدعوم بعد

callbacks غير مدعومة بعد


---

## 13. OOP الكامل (جديد في 3.3)


### 13.1 فئة أساسية


BMA_Pro : oop_demo .

class : Point .
    x = real .
    y = real .
    function : init ( px = real , py = real ) .
        self.x = px .
        self.y = py .
    end_func .
    function : sum return real .
        return self.x + self.y .
    end_func .
end_class .

variable : p = Point .

code :
    p = Point.new(3.0, 4.0) .
    writeline('p.x = ' + p.x) .
    writeline('p.sum = ' + p.sum) .
end .

### 13.2 الوراثة


class : Animal .
    protected name = string .
    function : init ( n = string ) .
        self.name = n .
    end_func .
    function : speak return string .
        return '...' .
    end_func .
    function : describe .
        writeline(self.name + ' says ' + self.speak) .
    end_func .
end_class .

class : Dog extends Animal .
    function : init ( n = string ) .
        super.init(n) .
    end_func .
    function : speak return string .
        return 'Woof' .
    end_func .
end_class .
extends — الوراثة

super.method(...) — استدعاء الأب

self.speak — تعددية الأشكال (يستدعي Dog.speak عند المثيل)


### 13.3 التغليف

المُعدِّل	الوصول
private	الفئة المعرِّفة فقط
protected	الفئة المعرِّفة + الورثة
(بدون)	عام

class : Counter .
    private count = integer .
    protected internal = integer .
    total = integer .               // عام
    function : inc .
        self.count = self.count + 1 .
    end_func .
    function : get_count return integer .
        return self.count .
    end_func .
end_class .

### 13.4 الطرق الساكنة


class : Calculator .
    static function : add ( a = integer , b = integer ) return integer .
        return a + b .
    end_func .
end_class .

code :
    writeline(Calculator.add(3, 4)) .
end .

### 13.5 الاستدعاء الباسكالي للطرق


counter.inc .                        // بلا أقواس (بلا معاملات) — جديد 3.3
counter.inc() .                      // يعمل أيضاً
writeline(counter.get_count) .       // بلا أقواس

### 13.6 الضمنيات

this و self أسماء مستعارة للمثيل الحالي

ClassName.new(args...) — إنشاء مثيل + استدعاء init

init هو المُنشئ (constructor) — يُستدعى تلقائياً


---

## 14. BMA_vcl (واجهات رسومية)


### 14.1 نظرة عامة

مكتبة Win32 مدمجة في bma.exe، تُتيح إنشاء نوافذ وأزرار وحقول إدخال.


### 14.2 الدوال المتاحة

الدالة	المعاملات	الإرجاع
vcl_create_form	(title, width, height)	مقبض النافذة (integer)
vcl_add_button	(form, text, x, y, w, h)	مقبض الزر
vcl_add_label	(form, text, x, y, w, h)	مقبض التسمية
vcl_add_edit	(form, text, x, y, w, h)	مقبض الحقل
vcl_add_checkbox	(form, text, x, y, w, h)	مقبض مربع الاختيار
vcl_set_text	(ctrl, text)	—
vcl_get_text	(ctrl)	string
vcl_set_enabled	(ctrl, bool)	—
vcl_set_visible	(ctrl, bool)	—
vcl_on_click	(ctrl, callback_name)	—
vcl_run	(form)	—
vcl_message_box	(title, text)	—

### 14.3 مثال كامل


BMA_Pro : hello_gui .

variable : form = integer , lbl = integer , btn = integer , count = integer .

function : on_click .
    count = count + 1 .
    vcl_set_text(lbl, 'Clicks: ' + count) .
end_func .

code :
    count = 0 .
    form = vcl_create_form('BMA VCL Demo', 400, 250) .
    lbl  = vcl_add_label(form, 'Clicks: 0', 100, 40, 200, 30) .
    btn  = vcl_add_button(form, 'Click Me', 100, 100, 200, 40) .
    vcl_on_click(btn, 'on_click') .
    vcl_run(form) .
end .
ملاحظة: VCL يعمل على Windows فقط. على أنظمة أخرى يرمي رسالة "not supported".


---

## 15. المكتبة القياسية


### 15.1 Math (native في natives.c)

pi()             3.14159265358979
e()              2.71828182845905
sqrt(x)          جذر تربيعي
abs(x)           قيمة مطلقة
sin(x), cos(x), tan(x)    مثلثات (راديان)
atan2(y, x)      arctan(y/x)
pow(x, y)        x^y
floor(x)         تقريب لأسفل
ceil(x)          تقريب لأعلى
round(x)         أقرب صحيح
min(a, b)        الأصغر
max(a, b)        الأكبر
log(x), log10(x), exp(x)
random()         [0, 1)
random_int(n)    [0, n)
gcd(a, b)        القاسم المشترك الأكبر  ← جديد 3.3
lcm(a, b)        المضاعف المشترك الأصغر ← جديد 3.3
factorial(n)     مضروب                   ← جديد 3.3
fibonacci(n)     فيبوناتشي               ← جديد 3.3
is_prime(n)      أولي؟                   ← جديد 3.3

### 15.2 Strings

length(s)                     طول
upper(s), lower(s)            تحويل حالة
trim(s)                       حذف مسافات
substring(s, start, len)      مقطع
index_of(s, sub)              الموقع (-1 = غير موجود)
contains(s, sub)              يحتوي؟
starts_with(s, p)             يبدأ بـ؟
ends_with(s, s2)              ينتهي بـ؟
replace(s, old, new)          استبدال
char_at(s, i)                 الحرف رقم i
repeat_str(s, n)              تكرار
reverse(s)                    عكس
newline()                     سطر جديد
tab()                         \t

### 15.3 HTTP (مدمج — يحتاج libcurl-x64.dll)

http_get(url)                 GET request → string
url_encode(s)                 URL encoding
url_decode(s)                 URL decoding

### 15.4 JSON (مدمج — cJSON)

json_valid(s)                 هل JSON صحيح؟
json_has(s, path)             هل المفتاح موجود؟
json_get(s, path)             قيمة نصية
json_get_int(s, path)         قيمة integer
json_get_real(s, path)        قيمة real
json_get_bool(s, path)        قيمة boolean
path يقبل النقاط والفهارس: 'user.name', 'scores[0]', 'a.b[2].c'


### 15.5 Files

read_file(path)               قراءة كاملة
write_file(path, content)     كتابة (استبدال)
append_file(path, content)    إضافة
file_exists(path)             هل موجود؟
delete_file(path)             حذف

---

## 16. أمثلة كاملة


### 16.1 Hello World


BMA_Pro : hello .
code :
    writeline('Hello, BMA!') .
end .

### 16.2 Calculator


BMA_Pro : calc .
variable : a = real , b = real , op = string , r = real .

function : compute ( x = real , y = real , o = string ) return real .
    if o == '+' then return x + y . end_if .
    if o == '-' then return x - y . end_if .
    if o == '*' then return x * y . end_if .
    if o == '/' then
        if y == 0 then return 0 . end_if .
        return x / y .
    end_if .
    return 0 .
end_func .

code :
    write('First: ') .      read(a) .
    write('Op: ') .         read(op) .
    write('Second: ') .     read(b) .
    r = compute(a, b, op) .
    writeline(a + ' ' + op + ' ' + b + ' = ' + r) .
end .

### 16.3 OOP + Inheritance


BMA_Pro : shapes .

class : Shape .
    protected name = string .
    function : init ( n = string ) .
        self.name = n .
    end_func .
    function : area return real .
        return 0.0 .
    end_func .
    function : describe .
        writeline(self.name + ' area = ' + self.area) .
    end_func .
end_class .

class : Circle extends Shape .
    private r = real .
    function : init ( radius = real ) .
        super.init('Circle') .
        self.r = radius .
    end_func .
    function : area return real .
        return pi() * self.r * self.r .
    end_func .
end_class .

variable : c = Circle .

code :
    c = Circle.new(5.0) .
    c.describe .
end .

### 16.4 HTTP + JSON


BMA_Pro : weather .
variable : raw = string .

code :
    raw = http_get('https://httpbin.org/get') .
    if json_valid(raw) then
        writeline('Origin: ' + json_get(raw, 'origin')) .
        writeline('URL: ' + json_get(raw, 'url')) .
    end_if .
end .

### 16.5 GUI (VCL)


BMA_Pro : gui_demo .
variable : form = integer , btn = integer , count = integer .

function : on_click .
    count = count + 1 .
    vcl_message_box('Clicked', 'Count: ' + count) .
end_func .

code :
    count = 0 .
    form = vcl_create_form('Demo', 400, 200) .
    btn  = vcl_add_button(form, 'Click', 100, 80, 200, 40) .
    vcl_on_click(btn, 'on_click') .
    vcl_run(form) .
end .

---

## 17. القواعد الذهبية


### 17.1 النحو

كل جملة تنتهي بنقطة . مسبوقة بمسافة — writeline('x') .

السلاسل النصية بـ '...' فقط (وليس "...")

'' داخل السلسلة = اقتباس حرفي — 'L''ALGERIE'

الكلمات المحجوزة lowercase

لا ;، لا {}، لا () حول الشروط

= للتعيين، == للمقارنة

<> بدل != — if x <> 0 then ...

النقطة قبل . في نهاية الجملة = . مفصولة بمسافة

self.x بدون مسافة — وصول للأعضاء


### 17.2 الدوال

الدوال بلا معاملات تُستدعى بلا أقواس: banner .

الدوال بمعاملات تُستدعى بأقواس: add(3, 4)

نوع الإرجاع اختياري — غيابه = void

الأقواس في التعريف اختيارية: function: banner . = function: banner() .


### 17.3 الأنواع

integer → real تلقائي (آمن)

real → integer ممنوع (استخدم floor/ceil/round)

integer → string تلقائي عبر +


### 17.4 المصفوفات

0-based (الفهرس الأول = 0)

length(arr) يرجع الحجم

[...] بحرفية تغيّر الحجم

تمرير بالمرجع


---

## 18. القيود الحالية


### 18.1 غير مدعوم

الميزة	البديل
try/catch	تحقق يدوي
struct	مصفوفة أو فئة
enum	ثوابت integer
switch/case	if/else
null/nil	قيم افتراضية
for each	for i = 0 to length-1
?:	if/else
++/--	i = i + 1
&&/||	and/or
!=	<>
\n escapes	newline()
Multi-line strings	+ newline() +
# comments	//
Default parameters	دوال متعددة

### 18.2 قيود FFI

8 معاملات كحد أقصى

لا struct

لا callbacks

لا real/double (xmm registers)


### 18.3 قيود OOP

لا interfaces / abstract classes

لا multiple inheritance

لا operator overloading

لا generics

لا static fields (فقط static methods)


### 18.4 VCL

Windows فقط

VCL Controls محدودة (button, label, edit, checkbox)

لا رسوميات متقدمة (canvas, graphics)

لا قوائم (menu)


---

## 19. البناء والتثبيت


### 19.1 المتطلبات

GCC (MinGW-w64 على Windows)

libcurl (headers + import library + DLL)

cJSON (cJSON.c + cJSON.h)

Windows SDK (لـ VCL)


### 19.2 البناء


cd C:\BMA
build.bat
يُنتج:

bin\bma.exe — المترجم

bin\libcurl-x64.dll — مطلوب وقت التشغيل


### 19.3 الاستخدام


bma --version                       إصدار
bma --help                          مساعدة
bma lex   file.bma                  عرض التوكنات
bma check file.bma                  فحص النحو
bma run   file.bma                  تنفيذ
bma -pack source.bma out.exe        توليد exe مستقل

### 19.4 بنية المشروع

C:\BMA\
├── bin\                    الناتج (bma.exe + DLLs)
├── build\                  ملفات بناء وسيطة
├── library\                مكتبات .bmalib + cJSON + libcurl
│   ├── cJSON\              cJSON.c + cJSON.h
│   ├── libcurl\            curl headers + libcurl.dll.a
│   ├── math.bmalib
│   ├── strings.bmalib
│   ├── json.bmalib
│   └── http.bmalib
├── src\                    الكود المصدري
│   ├── bma.h               الرأس الرئيسي
│   ├── ast.h               شجرة النحو
│   ├── value.h / value.c   نظام القيم
│   ├── arena.c             مدير الذاكرة
│   ├── error.c             تقارير الأخطاء
│   ├── lexer.c             المحلل اللفظي
│   ├── parser.c            المحلل النحوي
│   ├── interp.c            المفسّر
│   ├── natives.c           الدوال المدمجة
│   ├── BMA_vcl.c/h         واجهات رسومية
│   ├── BMA_FFI.c/h         دعم DLL
│   └── main.c              نقطة الدخول
├── tests\                  اختبارات
│   ├── basic\              أساسيات
│   ├── math\               رياضيات
│   ├── oop\                كائنية
│   ├── network\            شبكة
│   ├── apps\               تطبيقات
│   └── libs\               مكتبات
├── build.bat               سكربت البناء
└── README.md               هذا الملف

### 19.5 إصدار EXE مستقل


bma -pack my_program.bma my_program.exe
الملف الناتج يحتوي المترجم + المصدر في ملف واحد. عند التشغيل:

يقرأ المصدر من نهايته

ينفذ مباشرة

قيود:

لا يزال يحتاج libcurl-x64.dll (إن استخدم HTTP)

على Windows 10/11 يعمل بلا تثبيت


---

## 20. الخاتمة


### 20.1 معلومات الإصدار

اللغة	BMA (Boutelis Mohamed El Amine)
الإصدار	3.3.0
التاريخ	2026
المترجم	bma.exe (C11 + GCC)
الامتدادات	.bma , .bmalib
الترميز	UTF-8
المنصات	Windows 10/11 (رئيسي)

### 20.2 الملفات الأساسية

الملف	الحجم	الوظيفة
bma.h	~3.5 KB	الرأس الرئيسي
ast.h	~4 KB	شجرة النحو
value.h/.c	~2 KB	نظام القيم
arena.c	~1.5 KB	مدير الذاكرة
error.c	~1 KB	تقارير الأخطاء
lexer.c	~7 KB	المحلل اللفظي
parser.c	~24 KB	المحلل النحوي
interp.c	~28 KB	المفسّر
natives.c	~22 KB	الدوال المدمجة
BMA_vcl.c	~8 KB	واجهات رسومية
BMA_FFI.c	~4 KB	دعم DLL
main.c	~13 KB	نقطة الدخول

### 20.3 الترخيص

[يُحدد لاحقاً من قبل المؤلف]

### 20.4 المؤلف

Boutelis Mohamed El Amine — مؤسس لغة BMA


### 20.5 المساهمون

مفتوح للمساهمات


### 20.6 شكر خاص

فريق libcurl

فريق cJSON

مجتمع GCC/MinGW

---

<p align="center">
  <strong>BMA — لغة برمجة من الصفر، بلا حدود</strong><br>
  الإصدار 3.3.0 — 2026<br>
  <em>Created by Boutelis Mohamed El Amine</em>
</p>
