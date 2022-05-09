#TDayLight 
Clase para manejo de horario de verano

##Constructores
### constructor Create(AOwner:TReloj);

### function Actualizar:Boolean;
Actualiza desde el dispositivo los valores del 
### property Cargado:Boolean read FCargado;
Indica si ya se cargaron los valores iniciales

## Valores del horario de verano del dispositivo 
### property Soporte:Integer read FSoporte write FSoporte;
### property Inicio:string read FInicio write FInicio;
### property Fin:string read FFin write FFin;

### function Guardar(ASoporte:Integer; AInicio, AFin:String):Boolean; overload;
Cambiar el horario de verano

Nota: Vea el manual de usuario del SDK para poder saber como se escribe los valores del horario de verano

