Функция проверки ввода значений ******Checking()****** проверяет данные на входе и возвращает значения в зависимости от условий
``` haxe
int Checking()
{
	int x = 0;
	char check = '\0';
	while (scanf_s("%d%c", &x, &check, 1) != 2 || check != '\n' || x < 0)
	{
		printf("Error! Try Again!\n");
		while (getchar() != '\n');
	}
	return x;
}