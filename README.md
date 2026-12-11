<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=180&section=header&text=ft_printf&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%" alt="ft_printf" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2500&pause=700&color=2F81F7&center=true&vCenter=true&width=500&lines=Mi+propio+printf+en+C;Funciones+variádicas;42+Madrid+%7C+C" alt="Mi propio printf en C" />

</div>

## 📖 Descripción

Implementación propia de `printf` en **C**, empaquetada como la librería estática `libftprintf.a`. El proyecto trabaja las **funciones variádicas** (`va_start`, `va_arg`, `va_end`) y el formateo de distintos tipos de datos.

```c
int ft_printf(const char *format, ...);
```

Devuelve el número de caracteres impresos, o `-1` si falla la escritura.

## 🔤 Conversiones

| Especificador | Salida |
|---|---|
| `%c` | Un carácter |
| `%s` | Una cadena |
| `%p` | Una dirección de memoria en hexadecimal |
| `%d` / `%i` | Un entero con signo en base 10 |
| `%u` | Un entero sin signo en base 10 |
| `%x` / `%X` | Hexadecimal en minúsculas / mayúsculas |
| `%%` | El símbolo `%` |

## ⚙️ Compilación

```bash
make          # genera libftprintf.a
make clean    # borra los objetos
make fclean   # borra objetos y librería
make re       # recompila desde cero
```

## 🚀 Uso

```c
#include "ft_printf.h"

int	main(void)
{
	int	len;

	len = ft_printf("Hola %s, tienes %d proyectos\n", "Felipe", 5);
	ft_printf("Caracteres impresos: %d\n", len);
	ft_printf("Hex: %x | %X\n", 255, 255);
	return (0);
}
```

```bash
cc -Wall -Wextra -Werror main.c libftprintf.a -o demo
./demo
```

## ⭐ Bonus

| Flag | Efecto |
|---|---|
| `-` | Alinea a la izquierda |
| `0` | Rellena con ceros |
| `.` | Precisión |
| Número | Ancho mínimo |
| `#` | Añade el prefijo `0x` / `0X` |
| `+` | Muestra siempre el signo |
| Espacio | Deja un espacio antes de los positivos |

```bash
make bonus
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=90&section=footer" width="100%" alt="" />
