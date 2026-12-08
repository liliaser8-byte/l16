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

---

*Результат виконання*
<img width="1237" height="660" alt="Знімок екрана 2026-12-08 185539" src="https://github.com/user-attachments/assets/6aedfc2c-da67-4bf3-82b5-a17d2f893f1b" />
<img width="1348" height="755" alt="Знімок екрана 2026-12-08 185546" src="https://github.com/user-attachments/assets/4e960ba1-0996-4cc8-bf3e-50c5235c5f49" />
<img width="965" height="602" alt="Знімок екрана 2026-12-08 185559" src="https://github.com/user-attachments/assets/b13812a8-bc29-4d79-b08f-5539ab288f4b" />
<img width="1487" height="767" alt="Знімок екрана 2026-12-08 185605" src="https://github.com/user-attachments/assets/58d30e2f-e476-4ea1-95df-801f2187f191" />

---
### Короткий опис програми

Програма розроблена мовою програмування **C++/CLI** у середовищі Microsoft Visual Studio як застосунок **Windows Forms** на платформі .NET Framework. Вона реалізує структуру даних **«Черга» (Queue)** на базі узагальненого класу `System::Collections::Generic::Queue<int>`, що працює за принципом **FIFO** (*First In, First Out* — «першим прийшов — першим вийшов»). Програма дозволяє користувачеві задавати розмір черги цілих чисел, заповнювати її елементами, вилучати елементи з початку черги, візуально відстежувати її поточний стан у списку та обчислювати кількість непарних елементів черги.

---

### Як працює програма (алгоритм роботи)

Інтерфейс застосунку складається з поля введення розміру черги (`textBox1`), списку для відображення елементів (`listBox1`) та трьох функціональних кнопок:

1. **Введення розміру та додавання елементів (кнопка «Додати елементи»):**
* Програма зчитує максимальний розмір черги з поля `textBox1` і перевіряє, чи поточна кількість елементів (`myQueue1.Count`) менша за заданий ліміт.
* Якщо місце в черзі є, відкривається діалогове вікно `InputBox` для введення чергового цілого числа.
* Введене число додається в кінець черги методом `Enqueue()` та одночасно виводиться у компонент `listBox1`.
* Якщо кількість елементів досягла заданого розміру, у список виводиться повідомлення *«Досягнуто ліміт чисел»*.
2. **Вилучення елементів (кнопка «Видалити елементи»):**
* Програма перевіряє, чи була черга ініціалізована та чи містить вона елементи (`myQueue1.Count > 0`).
* За допомогою методу `Dequeue()` із початку черги вилучається найперший доданий елемент (відповідно до принципу FIFO).
* Список `listBox1` очищається та оновлюється актуальними елементами черги через цикл `for each`. Якщо черга вже порожня, виводиться повідомлення *«Черга порожня»*.
3. **Обчислення результату (кнопка «Обчислити»):**
* Програма послідовно перебирає всі елементи черги за допомогою циклу `for each`.
* Кожне число перевіряється на непарність умовою `value % 2 != 0` (остача від ділення на 2 не дорівнює нулю).
* Для кожного непарного числа лічильник збільшується на одиницю, після чого підсумкова кількість непарних елементів виводиться у діалоговому вікні `MessageBox`.

---

### Висновок

Під час виконання лабораторної роботи № 16 я ознайомилася з принципами організації структури даних «черга» (FIFO) та набула практичних навичок її реалізації мовою C++/CLI у середовищі Windows Forms із використанням класу `System::Collections::Generic::Queue<T>`. Було опановано основні методи роботи з чергою (`Enqueue()`, `Dequeue()`, властивість `Count`), організовано інтерактивне введення даних за допомогою `Microsoft::VisualBasic::Interaction::InputBox` та реалізовано алгоритм підрахунку кількості непарних елементів черги.
