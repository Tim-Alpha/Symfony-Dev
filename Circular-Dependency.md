# Symfony Circular Dependency Debugging Guide

This guide provides the essential Symfony commands for detecting and fixing **circular dependency errors** in your services.

---

## ✅ Circular Dependency Commands Available

### 🔍 Primary Commands

#### 1. Container Lint (Most Important)
```bash
php bin/console lint:container
```
- ✅ Checks for circular dependencies  
- ✅ Validates service definitions  
- ✅ Reports type compatibility issues  

#### 2. Cache Clear (Triggers Dependency Check)
```bash
php bin/console cache:clear
```
- ✅ Automatically checks circular dependencies during cache compilation  
- ✅ Fails fast if circular dependencies exist  
- ✅ Shows detailed error messages  

#### 3. Debug Container
```bash
php bin/console debug:container
```
- ✅ Lists all services  
- ✅ Shows service definitions  
- ✅ Reveals dependency chains  

---

### 🔧 Additional Diagnostic Commands

#### 4. Debug Autowiring
```bash
php bin/console debug:autowiring [ServiceName]
```
- ✅ Shows autowirable services  
- ✅ Validates service availability  
- ✅ Checks type hints  

#### 5. Debug Service Dependencies
```bash
php bin/console debug:container [ServiceName]
```
- ✅ Shows specific service details  
- ✅ Lists dependencies  
- ✅ Reveals circular references  

---

### 📊 Current Status Example

```bash
✅ php bin/console lint:container
[OK] The container was linted successfully: all services are injected with values that are compatible with their type declarations.

✅ php bin/console cache:clear  
[OK] Cache for the "dev" environment (debug=true) was successfully cleared.

✅ php bin/console debug:autowiring ProjectCacheHelper
[OK] ProjectCacheHelper is properly autowired and available.
```

---

### 🎯 Best Practices

1. Always run **`lint:container`** after making service changes  
2. Use **`cache:clear`** to trigger dependency validation  
3. Run **`debug:autowiring`** to verify new services are available  
4. Use **`debug:container [ServiceName]`** to inspect specific services  
