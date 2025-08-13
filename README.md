# تاسك React للمبتدئين: تطبيق قائمة المهام البسيط جداً

## الهدف من التاسك
بناء تطبيق بسيط لقائمة المهام - البيانات تتحفظ في الذاكرة فقط (لو قفلت التطبيق تختفي)

## المطلوب تنفيذه

### 1. الوظائف الأساسية فقط
- إضافة مهمة جديدة
- عرض قائمة بجميع المهام
- حذف المهام

### 2. التصميم المطلوب
- صفحة بسيطة جداً
- حقل إدخال (input) لكتابة المهمة
- زر "إضافة"
- قائمة تعرض المهام مع زر "حذف" لكل مهمة

### 3. المفاهيم الأساسية فقط
- `useState` Hook للـ state
- التعامل مع `onClick` و `onChange`
- عرض القوائم بـ `map()`

### 4. هيكل البيانات البسيط
```javascript
const [tasks, setTasks] = useState([]);
const [inputValue, setInputValue] = useState('');
```

### 5. خطوات التنفيذ (مبسطة)
1. إنشاء component واحد `SimpleTaskList`
2. إضافة state للمهام والـ input
3. عمل function لإضافة مهمة
4. عمل function لحذف مهمة
5. عرض القائمة

### 6. مثال الكود الأساسي
```javascript
import React, { useState } from 'react';

function SimpleTaskList() {
  const [tasks, setTasks] = useState([]);
  const [inputValue, setInputValue] = useState('');

  const addTask = () => {
    // اكتب الكود هنا
  };

  const deleteTask = (index) => {
    // اكتب الكود هنا
  };

  return (
    <div style={{padding: '20px'}}>
      <h1>قائمة المهام</h1>
      
      <input 
        value={inputValue}
        onChange={(e) => setInputValue(e.target.value)}
        placeholder="اكتب مهمة جديدة..."
      />
      <button onClick={addTask}>إضافة</button>
      
      <ul>
        {/* اعرض المهام هنا */}
      </ul>
    </div>
  );
}

export default SimpleTaskList;
```

### 7. نصائح مهمة
- ركز على الوظائف الأساسية فقط
- استخدم `console.log()` لمتابعة البيانات
- لا تقلق من التصميم، المهم الوظائف تشتغل

### المدة المتوقعة
1-2 ساعة فقط

## ملاحظة مهمة
البيانات هتختفي لو قفلت التطبيق - دا طبيعي ومطلوب في التاسك دا!


flowchart TD
    A[بداية التطبيق] --> B[إنشاء State: tasks = [], inputValue = '']
    B --> C[عرض واجهة المستخدم]
    C --> D{المستخدم يكتب في الـ Input؟}
    
    D -->|نعم| E[تحديث inputValue]
    E --> C
    
    D -->|لا| F{المستخدم ضغط زر إضافة؟}
    
    F -->|نعم| G{الـ Input فارغ؟}
    G -->|نعم| H[عرض تنبيه: اكتب مهمة أولاً]
    H --> C
    
    G -->|لا| I[إضافة المهمة للـ tasks Array]
    I --> J[مسح الـ inputValue]
    J --> K[إعادة عرض القائمة]
    K --> C
    
    F -->|لا| L{المستخدم ضغط حذف مهمة؟}
    
    L -->|نعم| M[حذف المهمة من الـ Array]
    M --> K
    
    L -->|لا| N[انتظار تفاعل المستخدم]
    N --> D
    
    style A fill:#e1f5fe
    style I fill:#c8e6c9
    style M fill:#ffcdd2
    style H fill:#fff3e0

