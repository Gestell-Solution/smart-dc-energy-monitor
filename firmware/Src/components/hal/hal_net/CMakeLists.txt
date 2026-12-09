# Wi-Fi and MQTT transport
# Add SRCS here when source files are written.
idf_component_register(
    INCLUDE_DIRS "include"
    REQUIRES mcal_wifi mcal_mqtt config
)
