@echo off
chcp 65001 >nul
title Восстановление панели задач Windows 10

echo [1/4] Перезапуск процессов панели задач и Проводника...
taskkill /f /im explorer.exe >nul 2>&1
taskkill /f /im ShellExperienceHost.exe >nul 2>&1
taskkill /f /im StartMenuExperienceHost.exe >nul 2>&1
taskkill /f /im SearchApp.exe >nul 2>&1

timeout /t 2 /nobreak >nul

echo [2/4] Очистка кэша иконок...
del /f /a /q "%localappdata%\IconCache.db" >nul 2>&1
del /f /a /q "%localappdata%\Microsoft\Windows\Explorer\iconcache*.db" >nul 2>&1

echo [3/4] Перерегистрация системных компонентов панели задач и Пуска...
powershell -NoProfile -ExecutionPolicy Bypass -Command "Get-ChildItem (Join-Path $env:SystemRoot 'SystemApps') -Directory | Where-Object {$_.Name -match 'ShellExperienceHost|StartMenuExperienceHost|Windows\.Search'} | ForEach-Object {$m = Join-Path $_.FullName 'AppxManifest.xml'; if (Test-Path $m) {Add-AppxPackage -DisableDevelopmentMode -Register $m -ErrorAction SilentlyContinue}}"

echo [4/4] Запуск Проводника...
start explorer.exe

echo.
echo Готово! Подождите 3-5 секунд, пока панель задач полностью загрузится.
pause