# NVS wrapper
# Add SRCS here when source files are written.
idf_component_register(
    INCLUDE_DIRS "include"
    REQUIRES nvs_flash
)
