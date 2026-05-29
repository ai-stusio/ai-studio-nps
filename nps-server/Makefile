.PHONY: help install run build test clean deps migrate seed

# 变量定义
BINARY_NAME=nps-server
BINARY_PATH=./bin/$(BINARY_NAME)
MAIN_PATH=./cmd/server/main.go

help:
	@echo "NPS Multi-tenant Server - Available Commands:"
	@echo "  make install    - Install dependencies"
	@echo "  make run        - Run the application"
	@echo "  make build      - Build the application"
	@echo "  make test       - Run tests"
	@echo "  make test-race  - Run tests with race detector"
	@echo "  make clean      - Clean build artifacts"
	@echo "  make deps       - Download dependencies"

# 安装依赖
install: deps

# 下载依赖
deps:
	go mod download
	go mod tidy

# 运行服务
run:
	go run $(MAIN_PATH)

# 构建二进制文件
build:
	mkdir -p bin
	go build -o $(BINARY_PATH) $(MAIN_PATH)
	@echo "Build complete: $(BINARY_PATH)"

# 运行测试
test:
	go test -v ./...

# 运行带竞态检测的测试
test-race:
	go test -race -v ./...

# 清理构建文件
clean:
	rm -rf bin/
	go clean

# 格式化代码
fmt:
	go fmt ./...

# 静态分析
lint:
	golangci-lint run ./...
