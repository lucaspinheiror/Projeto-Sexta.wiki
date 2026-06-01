*** Test Cases ***
Login Válido
    Open Browser    http://localhost:5173    chrome
    Input Text    id=email    usuario@email.com
    Input Password    id=senha    123456
    Click Button    Entrar
    Page Should Contain    Bem-vindo
    Close Browser