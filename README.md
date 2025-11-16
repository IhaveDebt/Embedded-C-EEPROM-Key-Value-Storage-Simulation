#include <stdio.h>
#include <string.h>

#define EEPROM_SIZE 256

uint8_t EEPROM[EEPROM_SIZE];

void eeprom_write(int addr, const char *data)
{
    int len = strlen(data);
    for (int i = 0; i < len; i++)
        EEPROM[addr + i] = data[i];
}

void eeprom_read(int addr, char *buff, int len)
{
    for (int i = 0; i < len; i++)
        buff[i] = EEPROM[addr + i];
    buff[len] = '\0';
}

int main()
{
    char out[32];

    eeprom_write(0, "username=admin");
    eeprom_write(30, "password=12345");

    eeprom_read(0, out, 14);
    printf("%s\n", out);

    eeprom_read(30, out, 15);
    printf("%s\n", out);

    return 0;
}
