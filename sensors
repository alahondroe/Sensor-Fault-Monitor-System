#include <stdio.h>

#define FAULT_LOW 0x01
#define FAULT_HIGH 0x02
#define FAULT_DISCONN 0x04

struct Sensor{
    char name[20];
    float value;
    unsigned char status;
};

//sensors[i] = *(sensors + i)
void printSensors(struct Sensor *sensor, int size){
    
    for(int i = 0; i < size; i++){
        printf("%s: %.2f | Status: ",
        sensor[i].name,
        sensor[i].value
        );
        
        if(sensor[i].status == 0){
            printf("OK");
        }
        if(sensor[i].status & FAULT_LOW){
            printf("LOW");
        }
        if(sensor[i].status & FAULT_HIGH){
            printf("HIGH");
        }
        if(sensor[i].status & FAULT_DISCONN){
            printf(" DISCONNECTED");
        }
        printf("\n");
    }
}

void checkFaults(struct Sensor *sensor, int size){
    
    float lowValues[4] = {0, 12, 1, 90};
    float highValues[4] = {80, 14, 10, 100};
    
    for(int i = 0; i < size; i++){
        
        if(sensor[i].value < lowValues[i]){
            sensor[i].status |= FAULT_LOW;
        }
        else{
            sensor[i].status &= ~FAULT_LOW;
        }
        if(sensor[i].value > highValues[i]){
            sensor[i].status |= FAULT_HIGH;
        }
        else{
            sensor[i].status &= ~FAULT_HIGH;
        }
    }
}

void simulateDisconnect(struct Sensor *sensor){
    sensor->status |= FAULT_DISCONN;
}

void clearFault(struct Sensor *sensor, unsigned char fault){
    sensor->status &= ~fault;
}

int smallMenu(int *choiceSmall){
    
        printf("Select Sensor:\n"
               "0 = Temperature\n"
               "1 = Voltage\n"
               "2 = Current\n"
               "3 = Pressure\n");
               
        scanf("%d", choiceSmall);
    
    if(*choiceSmall < 0 || *choiceSmall >= 4){
        printf("INVALID RESPONSE\n");
        return 0;
    }
    return 1;
}

int main(){
    
    struct Sensor sensors[4] = {
    {"Temperature", 85.5, 0},
    {"Voltage", 11.2, 0},
    {"Current", 4.6, 0},
    {"Pressure", 105.0, 0}
    };
    
    int choice = 0;
    
do{
    printf("Please select an option:\n"
           "1. Print sensors\n"
           "2. Check faults\n"
           "3. Simulate sensor disconnect\n"
           "4. Clear sensor fault\n"
           "5. Change sensor value\n"
           "6. Exit\n");
    
    scanf("%d", &choice);
    
    if(choice <= 0 || choice >=7){
        printf("\nINVALID RESPONSE\n");
        continue;
    }
    
    switch(choice){
    case 1:
        printSensors(sensors, 4);
        
        break;
        
    case 2:
        checkFaults(sensors, 4);
        printf("Faults Updated\n");
        
        break;
        
    case 3:
    int choiceSmall_3 = 0;
    
    if(smallMenu(&choiceSmall_3) == 0){
        break;
    }
    
    simulateDisconnect(&sensors[choiceSmall_3]);
        
        break;
        
    case 4:
    unsigned char fault;
    int choiceSmall_4 = 0;
    
    if(smallMenu(&choiceSmall_4) == 0){
        break;
    }
    fault = sensors[choiceSmall_4].status;
    clearFault(&sensors[choiceSmall_4], fault);
    
        break;
        
    case 5:
    int choiceSmall_5 = 0;
    float newValue = 0.0;
    
    if(smallMenu(&choiceSmall_5) == 0){
        break;
    } 
    printf("\nWhat will be the new value?:\n");
    scanf("%f", &newValue);
    sensors[choiceSmall_5].value = newValue;
    
    break;
    
    default:
        return 0; 
     }
    } while(choice != 6);
    
    return 0;
}
