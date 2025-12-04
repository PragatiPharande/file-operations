# file-operations
#include <stdio.h>

int main()
{ 
    char tasks[100];   
    printf("Enter no of today's task:\n");
    scanf("%s", tasks);   
    
    FILE *fptr;

    
    fptr = fopen("program.txt", "w");
    fprintf(fptr, "Today's task: %s\n", tasks);  
    fclose(fptr);

    int amount;   
    printf("Total completed tasks:\n");
    scanf("%d", &amount); 
    
    fptr = fopen("program.txt", "a"); 
    fprintf(fptr, "Tasks completed today: %d\n", amount); 
    fclose(fptr);

    printf("\nStay motivated and complete the incomplete tasks!\n");

    return 0;
}
