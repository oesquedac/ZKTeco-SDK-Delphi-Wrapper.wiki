# TReloj

Clase para administrar un reloj checador

## Constructores / Destructores
### constructor Create(AOwner:TRelojes);
Debe pertenecer a una instancia de TRelojes

### destructor Destroy; 

## Propiedades generales
### Modified: string;
No debe ser modificado, se usa para modificar parametros del reloj.

## Funciones auxiliares 
Estas funciones se usan para codificar / decodificar informacion del reloj (uso interno)
### function BNetSpeedEncode(speed: Integer): string;
### function BTimeDecode(const TimeStr: string): Integer;
### function BTimeEncode(MinuteSecond: Integer): string;
### function BNetSpeedDecode(const speed: string): Integer;

## Identificacion del reloj
### property Descripcion:String read FDescripcion write FDescripcion;
Nombre del reloj (debe ser unico)
### property IP:string read FIP write FIP;
Direccion IP del reloj (debe ser unica)
### property Puerto:Integer read FPuerto write FPuerto;
Puerto de conexion al reloj
### property DevID:Integer read FDevID;
Numero de dispostivo (debe ser unico)
### function GetDevID:Integer;
Obtiene del reloj el numero de dispositivo (no lee la propiedad)

## Conectar con el reloj
### property Conectado:Boolean read FConectado;
### function Conectar:Boolean;
### procedure Desconectar;

## Manejo de errores
### property ErrorCode:Integer read FErrorCode;
Ultimo Codigo de error ocurrido en el reloj
### function ErrorMsg:string; overload;
### function ErrorMsg(AErrorCode:Integer):string; overload;
Obtiene el texto del error en la propiedad ErrorCode

## Respaldo y restauracion del reloj
### function Respaldar(AArchivo:string):Boolean;
### function Restaurar(AArchivo:string):Boolean;
### function LimpiarDatos(ACualDatos:TLimpiarDatos):Boolean;
Eliminar información del reloj

## Status del dispositivo
### procedure ReadDeviceStatus;
### property DeviceStatus:TStringList read FDeviceStatus;
### procedure AddDeviceStatus(AMsg:String); overload;
### procedure AddDeviceStatus(AMsg:String; Args: array of const); overload;
### property OnDeviceStatusChange:TNotifyEvent read FOnDeviceStatusChange write FOnDeviceStatusChange;

## Informacion del dispositivo
### procedure LoadDeviceInfo;
### procedure SaveDeviceInfo;
### procedure InitModified;
### property DeviceInfo:TStringList read FDeviceInfo;

## Fecha y hora del dispositivo
### property FechaHora:TDateTime read FFechaHora write FFechaHora;
### function FechaHoraLeer:Boolean;
Leer desde el reloj

### function FechaHoraCambiar:Boolean; overload;
### function FechaHoraCambiar(AFechaHora:TDateTime):Boolean; overload;
Establecer fecha y hora personalizada
### function FechaHoraCambiarPC:Boolean;
Establece fecha y hora desde la computadora host

## Manejo de horario de verano
### property DayLight:TDayLight read FDayLight;
### function LoadDayLight:Boolean;
### function SaveDayLight:Boolean; overload;
### function SaveDayLight(ADayLight:TDayLight):Boolean; overload;
### function SaveDayLight(ASoporte:Integer; AInicio, AFin:String):Boolean; overload;

### function TotalUsuarios:Integer;
Total de usuarios capturados en el dispositivo
### function TotalRegistros:Integer;
Total de registros de checado en el dispositivo

### function TomarImagen:Boolean;
Obtiene una imagen del dispositivo

### procedure Beep(ADelayMS:Integer);
Emite un sonido el reloj

### function SubirArchivo(AArchivo:string):Boolean;
Sube imagenes al dispositivo, se usa para subir las fotos de personal

## Manejo del personal
### property Personal:TPersonal read FPersonal;
Ver clase TPersonal

## Manejo de asistencia
### property Asistencia:TAsistencia read FAsistencia;
Ver Clase TAsistencia

## Bitacora de manejo del reloh
### property Log:TLog read FLog;
Ver Clase TLog

