# Лабораторна робота №16

**Тема:** **Реалізація черги.**

**Мета:** *ознайомитись з поняттям черги, навчитись створювати програми для
реалізації черги.*

**Виконала:** Серветнік Лілія, 4 СОМ

**Варіант:** 13
---

## Завдання.
ЗАВДАННЯ. Проект «Черга». Написати програму реалізації алгоритму
з обов’язковими коментарями.

13.Створити чергу цілих чисел. Обчислити кількість непарних елементів черги.

### Хід роботи

### Код 
```cpp
#pragma once
#using <Microsoft.VisualBasic.dll>

using namespace System::Collections::Generic; // Підключення простору імен для роботи з Queue<T>

namespace l16 {

	using namespace System;
	using namespace System::ComponentModel;
	using namespace System::Collections;
	using namespace System::Windows::Forms;
	using namespace System::Data;
	using namespace System::Drawing;

	/// <summary>
	/// Summary for MyForm
	/// </summary>
	public ref class MyForm : public System::Windows::Forms::Form
	{
	public:
		MyForm(void)
		{
			InitializeComponent();
			//
			//TODO: Add the constructor code here
			//
		}

	protected:
		/// <summary>
		/// Clean up any resources being used.
		/// </summary>
		~MyForm()
		{
			if (components)
			{
				delete components;
			}
		}
	private: System::Windows::Forms::TextBox^ textBox1;
	protected:
	private: System::Windows::Forms::ListBox^ listBox1;
	private: System::Windows::Forms::Button^ button3;
	private: System::Windows::Forms::Button^ button2;
	private: System::Windows::Forms::Button^ button1;
	private: System::Windows::Forms::Label^ label2;
	private: System::Windows::Forms::Label^ label1;

	private:
		/// <summary>
		/// Required designer variable.
		/// </summary>
		System::ComponentModel::Container ^components;

#pragma region Windows Form Designer generated code
		/// <summary>
		/// Required method for Designer support - do not modify
		/// the contents of this method with the code editor.
		/// </summary>
		void InitializeComponent(void)
		{
			this->textBox1 = (gcnew System::Windows::Forms::TextBox());
			this->listBox1 = (gcnew System::Windows::Forms::ListBox());
			this->button3 = (gcnew System::Windows::Forms::Button());
			this->button2 = (gcnew System::Windows::Forms::Button());
			this->button1 = (gcnew System::Windows::Forms::Button());
			this->label2 = (gcnew System::Windows::Forms::Label());
			this->label1 = (gcnew System::Windows::Forms::Label());
			this->SuspendLayout();
			// 
			// textBox1
			// 
			this->textBox1->Location = System::Drawing::Point(231, 107);
			this->textBox1->Name = L"textBox1";
			this->textBox1->Size = System::Drawing::Size(100, 22);
			this->textBox1->TabIndex = 13;
			// 
			// listBox1
			// 
			this->listBox1->FormattingEnabled = true;
			this->listBox1->ItemHeight = 16;
			this->listBox1->Location = System::Drawing::Point(374, 92);
			this->listBox1->Name = L"listBox1";
			this->listBox1->Size = System::Drawing::Size(169, 180);
			this->listBox1->TabIndex = 12;
			// 
			// button3
			// 
			this->button3->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 10.2F, System::Drawing::FontStyle::Regular, System::Drawing::GraphicsUnit::Point,
				static_cast<System::Byte>(204)));
			this->button3->Location = System::Drawing::Point(389, 309);
			this->button3->Name = L"button3";
			this->button3->Size = System::Drawing::Size(125, 41);
			this->button3->TabIndex = 11;
			this->button3->Text = L"Обчислити";
			this->button3->UseVisualStyleBackColor = true;
			this->button3->Click += gcnew System::EventHandler(this, &MyForm::button3_Click);
			// 
			// button2
			// 
			this->button2->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 10.2F, System::Drawing::FontStyle::Regular, System::Drawing::GraphicsUnit::Point,
				static_cast<System::Byte>(204)));
			this->button2->Location = System::Drawing::Point(630, 190);
			this->button2->Name = L"button2";
			this->button2->Size = System::Drawing::Size(169, 70);
			this->button2->TabIndex = 10;
			this->button2->Text = L"Видалити елементи";
			this->button2->UseVisualStyleBackColor = true;
			this->button2->Click += gcnew System::EventHandler(this, &MyForm::button2_Click);
			// 
			// button1
			// 
			this->button1->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 10.2F, System::Drawing::FontStyle::Regular, System::Drawing::GraphicsUnit::Point,
				static_cast<System::Byte>(204)));
			this->button1->Location = System::Drawing::Point(630, 92);
			this->button1->Name = L"button1";
			this->button1->Size = System::Drawing::Size(169, 75);
			this->button1->TabIndex = 9;
			this->button1->Text = L"Додати елементи";
			this->button1->UseVisualStyleBackColor = true;
			this->button1->Click += gcnew System::EventHandler(this, &MyForm::button1_Click);
			// 
			// label2
			// 
			this->label2->AutoSize = true;
			this->label2->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 10.2F, System::Drawing::FontStyle::Regular, System::Drawing::GraphicsUnit::Point,
				static_cast<System::Byte>(204)));
			this->label2->Location = System::Drawing::Point(18, 107);
			this->label2->Name = L"label2";
			this->label2->Size = System::Drawing::Size(190, 20);
			this->label2->TabIndex = 8;
			this->label2->Text = L"Введіть розмір черги";
			// 
			// label1
			// 
			this->label1->AutoSize = true;
			this->label1->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 12, System::Drawing::FontStyle::Regular, System::Drawing::GraphicsUnit::Point,
				static_cast<System::Byte>(204)));
			this->label1->Location = System::Drawing::Point(77, 36);
			this->label1->Name = L"label1";
			this->label1->Size = System::Drawing::Size(757, 25);
			this->label1->TabIndex = 7;
			this->label1->Text = L"13.Створити чергу цілих чисел. Обчислити кількість непарних елементів черги.";
			// 
			// MyForm
			// 
			this->AutoScaleDimensions = System::Drawing::SizeF(8, 16);
			this->AutoScaleMode = System::Windows::Forms::AutoScaleMode::Font;
			this->ClientSize = System::Drawing::Size(895, 498);
			this->Controls->Add(this->textBox1);
			this->Controls->Add(this->listBox1);
			this->Controls->Add(this->button3);
			this->Controls->Add(this->button2);
			this->Controls->Add(this->button1);
			this->Controls->Add(this->label2);
			this->Controls->Add(this->label1);
			this->Name = L"MyForm";
			this->Text = L"MyForm";
			this->ResumeLayout(false);
			this->PerformLayout();

		}
		// Оголошення черги цілих чисел
		System::Collections::Generic::Queue<int> myQueue1;

		int lastAddedValue; // Змінна для збереження останнього доданого значення
		bool isQueueInitialized = false; // Прапорець ініціалізації черги
#pragma endregion
	private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
		// Перевіряємо, чи черга вже ініціалізована
		if (!isQueueInitialized)
		{
			isQueueInitialized = true; // Позначаємо чергу як ініціалізовану
		}

		// Отримуємо заданий розмір черги з текстового поля textBox1
		int size = Convert::ToInt32(textBox1->Text);

		// Перевіряємо, чи поточна кількість елементів у черзі менша за максимальний розмір
		if (myQueue1.Count < size)
		{
			// Викликаємо діалогове вікно InputBox для введення нового елемента черги
			String^ valueInput = Microsoft::VisualBasic::Interaction::InputBox("Введіть елемент черги:", "Додавання елементу", "0", -1, -1);
			// Якщо користувач натиснув Cancel або залишив поле порожнім, виходимо з методу
			if (valueInput == "")
			{
				return;
			}

			// Перетворюємо введений рядок у ціле число
			int inputValue = Convert::ToInt32(valueInput);

			// Додаємо елемент у кінець черги (принцип FIFO)
			myQueue1.Enqueue(inputValue);

			// Відображаємо доданий елемент у списку listBox1
			listBox1->Items->Add(inputValue.ToString());

			// Запам'ятовуємо останнє додане значення
			lastAddedValue = inputValue;
		}
		else
		{
			// Якщо черга заповнена, виводимо відповідне повідомлення
			listBox1->Items->Add("Досягнуто ліміт чисел");
		}
	}
private: System::Void button2_Click(System::Object^ sender, System::EventArgs^ e) {
	// Перевіряємо, чи була ініціалізована черга
	if (isQueueInitialized)
	{
		// Якщо черга не порожня, видаляємо перший елемент (First In First Out)
		if (myQueue1.Count > 0)
		{
			myQueue1.Dequeue(); // Вилучаємо перший елемент з початку черги
			listBox1->Items->Clear(); // Очищаємо список на формі

			// Перезаписуємо актуальні елементи черги у listBox1
			for each (int value in myQueue1)
			{
				listBox1->Items->Add(value.ToString());
			}
		}
		else
		{
			// Повідомлення, якщо всі елементи вже видалені
			listBox1->Items->Add("Черга порожня");
		}
	}
	else
	{
		// Повідомлення, якщо користувач ще не додавав елементи
		listBox1->Items->Add("Черга ще не була ініціалізована");
	}
}
private: System::Void button3_Click(System::Object^ sender, System::EventArgs^ e) {
	int oddCount = 0; // Змінна-лічильник для підрахунку кількості непарних елементів

	// Перебираємо всі елементи в черзі myQueue1
	for each (int value in myQueue1)
	{
		// Перевіряємо умову непарності числа (остача від ділення на 2 не дорівнює 0;
		// запис value % 2 != 0 коректно працює як для додатних, так і для від'ємних чисел)
		if (value % 2 != 0)
		{
			oddCount++; // Збільшуємо лічильник непарних елементів на 1
		}
	}

	// Виводимо знайдену кількість непарних елементів у діалоговому вікні
	MessageBox::Show("Кількість непарних елементів черги: " + oddCount.ToString(), "Результат");
}
};
}

```
```cpp
		// Оголошення черги цілих чисел
		System::Collections::Generic::Queue<int> myQueue1;

		int lastAddedValue; // Змінна для збереження останнього доданого значення
		bool isQueueInitialized = false; // Прапорець ініціалізації черги
#pragma endregion
	private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
		// Перевіряємо, чи черга вже ініціалізована
		if (!isQueueInitialized)
		{
			isQueueInitialized = true; // Позначаємо чергу як ініціалізовану
		}

		// Отримуємо заданий розмір черги з текстового поля textBox1
		int size = Convert::ToInt32(textBox1->Text);

		// Перевіряємо, чи поточна кількість елементів у черзі менша за максимальний розмір
		if (myQueue1.Count < size)
		{
			// Викликаємо діалогове вікно InputBox для введення нового елемента черги
			String^ valueInput = Microsoft::VisualBasic::Interaction::InputBox("Введіть елемент черги:", "Додавання елементу", "0", -1, -1);
			// Якщо користувач натиснув Cancel або залишив поле порожнім, виходимо з методу
			if (valueInput == "")
			{
				return;
			}

			// Перетворюємо введений рядок у ціле число
			int inputValue = Convert::ToInt32(valueInput);

			// Додаємо елемент у кінець черги (принцип FIFO)
			myQueue1.Enqueue(inputValue);

			// Відображаємо доданий елемент у списку listBox1
			listBox1->Items->Add(inputValue.ToString());

			// Запам'ятовуємо останнє додане значення
			lastAddedValue = inputValue;
		}
		else
		{
			// Якщо черга заповнена, виводимо відповідне повідомлення
			listBox1->Items->Add("Досягнуто ліміт чисел");
		}
	}
private: System::Void button2_Click(System::Object^ sender, System::EventArgs^ e) {
	// Перевіряємо, чи була ініціалізована черга
	if (isQueueInitialized)
	{
		// Якщо черга не порожня, видаляємо перший елемент (First In First Out)
		if (myQueue1.Count > 0)
		{
			myQueue1.Dequeue(); // Вилучаємо перший елемент з початку черги
			listBox1->Items->Clear(); // Очищаємо список на формі

			// Перезаписуємо актуальні елементи черги у listBox1
			for each (int value in myQueue1)
			{
				listBox1->Items->Add(value.ToString());
			}
		}
		else
		{
			// Повідомлення, якщо всі елементи вже видалені
			listBox1->Items->Add("Черга порожня");
		}
	}
	else
	{
		// Повідомлення, якщо користувач ще не додавав елементи
		listBox1->Items->Add("Черга ще не була ініціалізована");
	}
}
private: System::Void button3_Click(System::Object^ sender, System::EventArgs^ e) {
	int oddCount = 0; // Змінна-лічильник для підрахунку кількості непарних елементів

	// Перебираємо всі елементи в черзі myQueue1
	for each (int value in myQueue1)
	{
		// Перевіряємо умову непарності числа (остача від ділення на 2 не дорівнює 0;
		// запис value % 2 != 0 коректно працює як для додатних, так і для від'ємних чисел)
		if (value % 2 != 0)
		{
			oddCount++; // Збільшуємо лічильник непарних елементів на 1
		}
	}

	// Виводимо знайдену кількість непарних елементів у діалоговому вікні
	MessageBox::Show("Кількість непарних елементів черги: " + oddCount.ToString(), "Результат");
}
};
}

```

*Результат виконання*
<img width="1447" height="713" alt="image" src="https://github.com/user-attachments/assets/9c6c5379-4bcc-4956-8c1b-c91819dbb9d6" />

```
Введіть розмір черги: 5
Введіть 5 цілих чисел:
14
10
-7
14
16
Кількість непарних елементів у черзі: 1
```

---
### Короткий опис програми

Програма написана мовою C++ і призначена для створення динамічної черги цілих чисел з використанням стандартного шаблону `std::queue` та підрахунку кількості непарних елементів у цій черзі.

---

### Як працює програма

1. **Підключення бібліотек та ініціалізація:** Програма підключає бібліотеку `<queue>` для роботи з чергою та створює порожній об'єкт `queue<int> q`, а також змінну-лічильник `oddCount = 0`.
2. **Введення даних:** Користувач із клавіатури вводить бажану кількість елементів черги `n`, після чого в циклі `for` почергово вводить самі цілі числа, які методом `q.push(x)` додаються в кінець черги.
3. **Опрацювання черги:** У циклі `while (!q.empty())` програма перевіряє чергу, доки вона не стане порожньою:
* за допомогою методу `q.front()` отримує значення першого (поточного) елемента черги;
* перевіряє умову непарності `q.front() % 2 != 0` — якщо остача від ділення на 2 не дорівнює нулю, лічильник `oddCount` збільшується на 1;
* методом `q.pop()` видаляє перевірений елемент із початку черги, щоб перейти до наступного.
4. **Виведення результату:** Після очищення черги програма виводить на екран підраховану кількість непарних елементів.

---

### Висновок

Під час виконання лабораторної роботи № 15 я ознайомилася з поняттям черги як динамічної структури даних, що функціонує за принципом FIFO (*«перший прийшов — перший пішов»*). Набула практичних навичок роботи зі стандартним контейнером `std::queue` мови C++ та його основними методами (`push()`, `pop()`, `front()`, `empty()`) для додавання, перегляду, видалення та опрацювання елементів черги.
