Código em Lazarus

``unit Unit1;``

``{$mode objfpc}{$H+}``

``interface``

``uses``
  ``Classes, SysUtils, Forms, Controls, Graphics, Dialogs, StdCtrls, Math;``

``type``
  ``TForm1 = class(TForm)``
    ``Button1: TButton;``
    ``Edit1: TEdit;``
    ``Edit2: TEdit;``
    ``Edit3: TEdit;``
    ``Label1: TLabel;``
    ``Label2: TLabel;``
    ``Label3: TLabel;``
    ``Label4: TLabel;``
    ``procedure Button1Click(Sender: TObject);``
  ``private``

  ``public``

  ``end;``

``var``
  ``Form1: TForm1;``

``implementation``

``{$R *.lfm}``

``function CalcularAngulos(L1, L2, L3, x, y: Double): TStringList;``
``var``
  ``theta1, theta2, theta3: Double;``
  ``Angulos: TStringList;``
``begin``
  ``// Calcula o comprimento horizontal (hipotenusa) do primeiro segmento (L1)``
  ``L1 := Sqrt(Power(x, 2) + Power(y, 2));``

  ``// Calcula o ângulo entre L1 e a linha horizontal (em radianos)``
  ``theta1 := ArcCos(x / L1);``

  ``// Calcula o ângulo entre L1 e L2 usando a lei dos cossenos``
  ``theta2 := ArcCos((Power(L1, 2) + Power(L2, 2) - Power(L3, 2)) / (2 * L1 * L2));``

  ``// Calcula o ângulo entre L2 e L3 usando a lei dos cossenos``
  ``theta3 := ArcCos((Power(L2, 2) + Power(L3, 2) - Power(L1, 2)) / (2 * L2 * L3));``

  ``// Armazena os ângulos em uma lista de strings``
  ``Angulos := TStringList.Create;``
  ``Angulos.Add(FloatToStr(RadToDeg(theta1))); // Convertendo para graus``
  ``Angulos.Add(FloatToStr(RadToDeg(theta2))); // Convertendo para graus``
  ``Angulos.Add(FloatToStr(RadToDeg(theta3))); // Convertendo para graus``

  ``Result := Angulos;``
``end;``

``procedure TForm1.Button1Click(Sender: TObject);``
``var``
  ``L1, L2, L3, x, y: Double;``
  ``Angulos: TStringList;``
``begin``
  ``// Obtém os comprimentos dos segmentos e as coordenadas XY dos componentes de edição``
  ``L1 := StrToFloat(Edit1.Text);``
  ``L2 := StrToFloat(Edit2.Text);``
  ``L3 := StrToFloat(Edit3.Text);``
  ``x := StrToFloat(InputBox('Posição Final', 'Digite a coordenada X:', ''));``
  ``y := StrToFloat(InputBox('Posição Final', 'Digite a coordenada Y:', ''));``

  ``// Calcula os ângulos``
  ``Angulos := CalcularAngulos(L1, L2, L3, x, y);``

  ``// Exibe os ângulos``
  ``Label1.Caption := 'Ângulo do primeiro segmento: ' + Angulos[0] + ' graus';``
  ``Label2.Caption := 'Ângulo do segundo segmento: ' + Angulos[1] + ' graus';``
  ``Label3.Caption := 'Ângulo do terceiro segmento: ' + Angulos[2] + ' graus';``

  ``// Libera a memória da lista de ângulos``
  ``Angulos.Free;``
``end;``

``end.``

Código em Python
`import math`

`# Comprimentos dos segmentos (defina os valores adequados para sua aplicação)`
`L1_LENGTH = 10`
`L2_LENGTH = 8`
`L3_LENGTH = 6`

`def calcular_angulos(x, y):`
    `# Calcula o comprimento horizontal (hipotenusa) do primeiro segmento (L1)`
    `L1 = math.sqrt(x ** 2 + y ** 2)`

    `# Calcula o ângulo entre L1 e a linha horizontal (em radianos)`
    `theta1 = math.acos(x / L1)`

    `# Calcula o ângulo entre L1 e L2 usando a lei dos cossenos`
    `theta2 = math.acos((L1 ** 2 + L2_LENGTH ** 2 - L3_LENGTH ** 2) / (2 * L1 * L2_LENGTH))`

    `# Calcula o ângulo entre L2 e L3 usando a lei dos cossenos`
    `theta3 = math.acos((L2_LENGTH ** 2 + L3_LENGTH ** 2 - L1 ** 2) / (2 * L2_LENGTH * L3_LENGTH))`

    `# Retorna os ângulos em graus`
    `return math.degrees(theta1), math.degrees(theta2), math.degrees(theta3)`

`def main():`
    `# Obtém as coordenadas XY do usuário`
    `x = float(input("Digite a coordenada X: "))`
    `y = float(input("Digite a coordenada Y: "))`

    `# Calcula os ângulos`
    `angulos = calcular_angulos(x, y)`

    `# Exibe os ângulos`
    `print("Ângulo do primeiro segmento:", angulos[0], "graus")`
    `print("Ângulo do segundo segmento:", angulos[1], "graus")`
    `print("Ângulo do terceiro segmento:", angulos[2], "graus")`

`if __name__ == "__main__":`
    `main()`

