cmake_minimum_required(VERSION 3.22)

project(Soundwave05 VERSION 0.1.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(SOUNDWAVE05_BUILD_JUCE "Build using JUCE" OFF)

if(SOUNDWAVE05_BUILD_JUCE)
  find_package(JUCE CONFIG REQUIRED)

  juce_add_plugin(Soundwave05
    COMPANY_NAME "Soundwave05"
    PRODUCT_NAME "Soundwave05"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS TRUE
    COPY_PLUGIN_AFTER_BUILD FALSE
    PLUGIN_MANUFACTURER_CODE Sw05
    PLUGIN_CODE Sw05
    FORMATS VST3 Standalone
  )

  juce_generate_juce_header(Soundwave05)
  target_sources(Soundwave05 PRIVATE src/PluginProcessor.cpp src/PluginEditor.cpp)
  target_compile_definitions(Soundwave05
    PRIVATE JUCE_WEB_BROWSER=0
            JUCE_USE_CURL=0
            JUCE_VST3_CAN_REPLACE_VST2=0
  )
  target_link_libraries(Soundwave05 PRIVATE juce::juce_audio_utils)
endif()
