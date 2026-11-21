idf_component_register(SRCS "main.cpp" 
                    "../drivers/ODESC_Driver/odesc_driver.cpp" 
                    "../drivers/CAN_Manager/can_manager.cpp"
                    "../drivers/CAN_Manager/can_driver.cpp"
                    "../drivers/ODESC_Servo/odesc_servo.cpp"
                    "../drivers/SSD1306_Driver/fonts/16pt/font_16pt.cpp"
                    "../drivers/SSD1306_Driver/ssd1306.cpp"
                    INCLUDE_DIRS ".")
