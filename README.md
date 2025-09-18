#include <stdio.h>
#include <stdlib.h>
#include <time.h>

char* map_services(int choice);

float income = 0;
float spent = 0;

// Har bir kategoriya uchun budjet
float baytul_mol = 0;
float oila_uchun = 0;
float talim_uchun = 0;
float biznes_rivoj = 0;

void enterIncome() {
    printf("Oylik tushum miqdorini kiriting (so'm): ");
    scanf("%f", &income);

    baytul_mol = income * 0.1;
    oila_uchun = income * 0.3;
    talim_uchun = income * 0.2;
    biznes_rivoj = income * 0.4;

    printf("\nTushum muvaffaqiyatli kiritildi!\n");
    printf("Baytul mol uchun: %.0f\nOila budjeti: %.0f\nTalim uchun: %.0f\nBiznes rivoji uchun: %.0f\n",
        baytul_mol, oila_uchun, talim_uchun, biznes_rivoj);
}
void enterIncome2(){
printf("Kunlik tushum miqdorini kiriting (so'm): ");
    scanf("%f", &income);

    baytul_mol = income * 0.1;
    oila_uchun = income * 0.3;
    talim_uchun = income * 0.2;
    biznes_rivoj = income * 0.4;

    printf("\nTushum muvaffaqiyatli kiritildi!\n");
    printf("Baytul mol uchun: %.0f\nOila budjeti: %.0f\nTalim uchun: %.0f\nBiznes rivoji uchun: %.0f\n",
        baytul_mol, oila_uchun, talim_uchun, biznes_rivoj);

}
void addExpense() {
    int choose;
    float amount;
    char *category = NULL;

    printf("Xarajat bolimini tanlang:\n 1.Baytul mol:\n 2.Oila uchun:\n 3.Talim uchun\n 4.Biznes rivoji uchun: "); // choose qilib tanlashi kerak
    scanf(" %d", &choose);

    char* service = map_services(choose);

    // Joriy vaqtni olish
    time_t now = time(NULL);
    struct tm *t = localtime(&now);
    char time_str[20];
    strftime(time_str, sizeof(time_str), "%Y-%m-%d %H:%M", t);

    printf("Xarajat summasi (so'm): ");
    scanf("%f", &amount);

    spent += amount;

    FILE *fp = fopen("expenses.txt", "a");
    if (fp != NULL) {
        fprintf(fp, "[%s] %s | %.2f so'm\n", time_str, service, amount);
        fclose(fp);
    }

    printf("Xarajat qo‘shildi!\n");
}

void showBudgets() {
    printf("\n--- Budjet Qolgan Miqdori ---\n");
    printf("Baytul mol uchun: %.0f so'm\n", baytul_mol);
    printf("Oila budjeti: %.0f so'm\n", oila_uchun);
    printf("Talim uchun: %.0f so'm\n", talim_uchun);
    printf("Biznes rivoji uchun: %.0f so'm\n", biznes_rivoj);
}

void showExpenses() {
    char ch;
    FILE *fp = fopen("expenses.txt", "r");
    if (fp == NULL) {
        printf("Xarajatlar topilmadi.\n");
        return;
    }

    printf("\n--- Barcha xarajatlar ---\n");
    while ((ch = fgetc(fp)) != EOF) {
        putchar(ch);
    }
    fclose(fp);
}

int main() {
    int choice;

    do {
        printf("\n\n==== Budjet Dasturi ====\n");
        printf("1. Oylik tushumni kiritish\n");
        printf("2. Kunlik tushumni kiritish\n");
        printf("3. Kunlik Xarajatlar qo‘shish\n"); 
        printf("4. Barcha xarajatlarni ko‘rish\n");
        printf("5. Budjet balansini ko‘rish\n");
        printf("6. Chiqish\n");
        printf("Tanlov: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                enterIncome();
                break;
            case 2:
                enterIncome2();
                break;
            case 3:
                addExpense();
                break;
            case 4:
                showExpenses();
                break;
            case 5:
                showBudgets();
                break;
            case 6:
                printf("Chiqilmoqda...\n");
                break;
            default:
                printf("Noto‘g‘ri tanlov!\n");
        }

    } while (choice != 6);

    return 0;
}


char* map_services(int choice){
    switch(choice) {
        case 1:
            return "Baytul mol";
            break;
        case 2:
            return "Oila uchun";
            break;
        case 3:
            return "Talim uchun";
            break;
        case 4:
            return "Biznes rivoji uchun";
            break;
        default:
            printf("Noto'g'ri tanlov!\n");
            return "";
    }
}
