; ========================================
; Warehouse Loading Bay Control System
; PIC18F45K20/PIC18F25K20
; ========================================

LIST P=18F45K20  ; Define the PIC microcontroller
#include <P18F45K20.INC>

; Configuration Bits
CONFIG FOSC = HS    ; High-speed oscillator
CONFIG WDT = OFF    ; Watchdog Timer disabled
CONFIG LVP = OFF    ; Low Voltage Programming disabled

; ========================================
; Define Registers & Ports
; ========================================
COUNT EQU 0x20       ; Counter for bin
STEPPER EQU PORTB    ; Stepper Motor Control (4-bit output)
LDR_SENSOR EQU PORTA ; LDR sensor input (AN0)
DISPLAY EQU PORTC    ; 7-Segment Display
BUZZER EQU PORTD,0   ; Buzzer Output (RD0)
BUTTON EQU PORTA,1   ; Operator Reset Button (RA1)

; ========================================
; Main Program Start
; ========================================
ORG 0x00
    GOTO INIT

ORG 0x08
    GOTO ISR    ; Interrupt Service Routine

; ========================================
; Initialization Routine
; ========================================
INIT:
    CLRF COUNT    ; Reset parcel count
    CLRF DISPLAY  ; Clear 7-segment display
    BSF TRISB,0   ; Set Stepper motor pins as output
    BCF STEPPER,0 ; Turn off stepper motor
    BSF TRISA,0   ; Set LDR sensor pin as input
    BSF TRISA,1   ; Set Button as input
    BSF TRISD,0   ; Set Buzzer as output
    
    MOVLW B'00000001'  ; Select AN0 (LDR) as Analog Input
    MOVWF ADCON0       ; Configure ADC
    MOVLW B'00001110'  ; Configure ADC clock and format
    MOVWF ADCON1
    
    BCF INTCON, GIE    ; Disable interrupts during setup
    BCF INTCON, PEIE   ; Disable Peripheral Interrupts
    
    BSF INTCON, GIE    ; Enable Global Interrupts
    BSF INTCON, PEIE   ; Enable Peripheral Interrupts
    
MAIN_LOOP:
    CALL CHECK_LDR    ; Check if a parcel is detected
    CALL UPDATE_DISPLAY ; Update the 7-segment display
    CALL CHECK_BIN    ; Check if the bin is full
    CALL CHECK_BUTTON ; Check if operator resets the bin
    GOTO MAIN_LOOP

; ========================================
; Check LDR Sensor for Parcel Detection
; ========================================
CHECK_LDR:
    BTFSS LDR_SENSOR,0 ; If LDR detects an object
    RETURN
    INCF COUNT, F      ; Increment parcel count
    RETURN

; ========================================
; Update 7-Segment Display
; ========================================
UPDATE_DISPLAY:
    MOVF COUNT, W     ; Move count to W register
    MOVWF DISPLAY     ; Update display
    RETURN

; ========================================
; Check if Bin is Full
; ========================================
CHECK_BIN:
    MOVLW 0x09        ; Bin Capacity = 9 parcels
    CPFSEQ COUNT      ; Compare count with 9
    RETURN
    CALL STOP_CONVEYOR
    CALL MORSE_CODE   ; Send Morse Code "BIN FULL"
    RETURN

; ========================================
; Stop Conveyor Belt (Stepper Motor OFF)
; ========================================
STOP_CONVEYOR:
    BCF STEPPER,0     ; Stop motor
    RETURN

; ========================================
; Generate Morse Code for "BIN FULL"
; ========================================
MORSE_CODE:
    BSF BUZZER        ; Turn on buzzer
    CALL DELAY        ; Short beep
    BCF BUZZER        ; Turn off buzzer
    CALL DELAY
    RETURN

; ========================================
; Check if Operator Resets Bin
; ========================================
CHECK_BUTTON:
    BTFSC BUTTON      ; If button is pressed
    RETURN
    CLRF COUNT        ; Reset bin count
    BSF STEPPER,0     ; Restart conveyor belt
    RETURN

; ========================================
; Simple Delay Subroutine
; ========================================
DELAY:
    MOVLW D'255'
    MOVWF 0x21
DELAY_LOOP:
    DECFSZ 0x21, F
    GOTO DELAY_LOOP
    RETURN

END
