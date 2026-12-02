cmake_minimum_required(VERSION 3.16)

project(Calculator LANGUAGES CXX)

add_executable(calc
	calc.cpp
	lexer.cpp
	parser.cpp
	visitor.cpp
)

set_target_properties(calc PROPERTIES
	CXX_STANDARD 20
	CXX_STANDARD_REQUIRED ON
	CXX_EXTENSIONS OFF
)

target_compile_options(calc PRIVATE
	-Wall
	-Wextra
	-Wpedantic
	-g
)

install(TARGETS calc RUNTIME DESTINATION bin)
