---
title: Tokens de medios
description: Tokens de medios
exl-id: 7e486d2c-e078-464d-90b1-14e2cfb4d20a
product_v2:
  - id: f002a92a-b99f-47a4-90c8-65e0e415bc7a
    internal-label: Pass
source-git-commit: 6fdd77e300d01269357d7917702f31aef35d6751
workflow-type: tm+mt
source-wordcount: '726'
ht-degree: 0%
---
# Tokens de medios {#media-tokens}

>[!IMPORTANT]
>
> El contenido de esta página se proporciona únicamente con fines informativos. El uso de esta API requiere una licencia actual de Adobe. No se permite el uso no autorizado.

El token de medios es un token generado por la autenticación de Adobe Pass [API REST V2](/help/authentication/integration-guide-programmers/rest-apis/rest-api-v2/rest-api-v2-overview.md) después de una decisión de autorización destinada a proporcionar acceso de visualización al contenido protegido (recurso).

El token de medios es válido durante un periodo de tiempo limitado y corto (7 minutos predeterminados) especificado en el momento del problema, lo que indica el límite de tiempo antes de que la aplicación cliente deba verificarlo y utilizarlo. El token de medios está restringido a un solo uso y nunca debe almacenarse en caché.

El token de medios consiste en una cadena firmada basada en la Infraestructura de claves públicas (PKI) enviada en texto no cifrado. Con la protección basada en PKI, el token se firma con una clave asimétrica emitida a Adobe por una entidad de certificación (CA).

El token de medios se pasa al programador, que lo valida mediante el verificador de tokens de medios antes de iniciar el flujo de vídeo para garantizar la seguridad de acceso para ese recurso.

El verificador de tokens de medios es una biblioteca distribuida por la autenticación de Adobe Pass que verifica la autenticidad de un token de medios.

## Media Token Verifier {#media-token-verifier}

Para garantizar el acceso seguro antes de iniciar el flujo de vídeo, la autenticación de Adobe Pass recomienda que los programadores envíen el token de medios a su propio servicio back-end integrando la biblioteca del verificador de tokens de medios. El tiempo de vida (TTL) del token de medios está diseñado para tener en cuenta los posibles problemas de sincronización de reloj entre el servidor que genera el token y el servidor de validación.

La autenticación de Adobe Pass recomienda encarecidamente no analizar el token de medios y extraer directamente sus datos, ya que el formato del token no está garantizado y puede cambiar en el futuro. La biblioteca del verificador de tokens de medios debe ser la única herramienta utilizada para analizar el contenido del token.

Descargue la biblioteca de Media Token Verifier desde el siguiente vínculo:

* https://tve.zendesk.com/hc/en-us/articles/204963159-Media-Token-Verifier-library

La biblioteca de Media Token Verifier requiere Java versión 8 o superior y admite el uso de un proveedor de extensión de criptografía Java (JCE) preferido para el algoritmo de firma (`SHA256WithRSA`).

La distribución de Media Token Verifier incluye:

* Clave pública de Adobe.
* API de verificación de token (`ITokenVerifier.java`).
* Implementación de referencia (`com.adobe.entitlement.test.EntitlementVerifierTest.java`).
* Almacén de claves de certificado (`media_token_keystore.jks`).
* Dependencias de tiempo de ejecución en `mediatoken-verifier-VERSION-application-with-dependencies.jar`. El elemento delgado `mediatoken-verifier-VERSION.jar` requiere estas dependencias por separado.

>[!IMPORTANT]
> 
> La contraseña predeterminada para el almacén de claves de certificado incluido es `123456`.

>[!IMPORTANT]
>
> El `serializedToken` devuelto por la API de REST V1 y V2 tiene codificación Base64. Descodificarlo como UTF-8 antes de pasarlo a `getInstance(...)`; de lo contrario, la verificación devuelve `INVALID_SIGNATURE`. El siguiente ejemplo acepta el valor codificado y realiza esta descodificación.

### Métodos {#methods}

La interfaz `ITokenVerifier` define los siguientes métodos:

* El método `isValid()` utilizado para validar el token de medios. Acepta un solo argumento, el [identificador de recurso](/help/authentication/integration-guide-programmers/features-standard/entitlements/decisions.md#resource-identifier). Si el identificador de recurso proporcionado es `null`, el método valida solo la autenticidad y el período de validez del token de medios.

  El método `isValid()` devuelve uno de los siguientes valores de estado:

  | Estado | Significado |
  |----------------------|-------------------------------------------|
  | VALID_TOKEN | Validaciones de token correctas |
  | INVALID_TOKEN_FORMAT | Formato de token no válido |
  | INVALID_SIGNATURE | No se pudo validar la autenticidad del token |
  | TOKEN_EXPIRED | TTL de token no válido |
  | INVALID_RESOURCE_ID | El token no es válido para el recurso determinado |
  | ERROR_DESCONOCIDO | El token aún no se ha validado |

* El método `getResourceID()` se utilizó para recuperar el identificador de recurso asociado con el token de medios y compararlo con el identificador devuelto por la respuesta de decisión de autorización.

* El método `getTimeIssued()` utilizado para recuperar la hora en que se emitió el token de medios.

* El método `getTimeToLive()` utilizado para recuperar el TTL del token de medios en milisegundos.

* El método `getUserSessionGUID()` utilizado para recuperar un GUID anónimo establecido por MVPD.

* El método `getMvpdId()` utilizado para recuperar el identificador de MVPD que autenticó al usuario.

* El método `getProxyMvpdId()` utilizado para recuperar el identificador del MVPD proxy que autenticó al usuario.

### Muestra {#sample}

El archivo Media Token Verifier contiene una implementación de referencia (`com.adobe.entitlement.test.EntitlementVerifierTest.java`) y un ejemplo de invocación de la API con la clase de prueba. Este ejemplo (`com.adobe.entitlement.test.EntitlementVerifierTest.java`) ilustra la integración de la biblioteca de Media Token Verifier en un servidor multimedia.

```JAVA
package com.adobe.entitlement.test;

import com.adobe.entitlement.verifier.CryptoDataHolder;
import com.adobe.entitlement.verifier.ITokenVerifier;
import com.adobe.entitlement.verifier.ITokenVerifierFactory;
import com.adobe.entitlement.verifier.SimpleTokenPKISignatureVerifierFactory;
import com.adobe.entitlement.verifier.SignatureVerificationCredential;
import java.io.InputStream; 
import java.nio.charset.StandardCharsets;
import java.util.Base64;

public class EntitlementVerifierTest { 
    String mRequestorID = null;
    String mTokenToVerify = null;
    String mPathToCertificate = null;
    String mKeystoreType = null;
    String mKeystorePasswd = null;
    String mResourceID = null;

    public static void main(String[] args) { 
        if (args == null || args.length < 2 ) {
            System.out.println("Incorrect args: Usage: EntitlementVerifierTest requestorID tokenToVerify [resourceID]");
            return;
        } 
        String requestorID = args[0];
        String tokenToVerify = args[1];
        String pathToCertificate = "media_token_keystore.jks"; // the default keystore provided in the entitlement jar 
        String keystoreType = "jks";
        String keystorePasswd = "123456"; // password for the default keystore 
        if (requestorID == null || tokenToVerify == null) {
            System.out.println("One or more arguments is null");
            return;
        } 
        tokenToVerify = new String(Base64.getDecoder().decode(tokenToVerify),
                StandardCharsets.UTF_8);
        System.out.println("RequestorID: " + requestorID);
        System.out.println("cert: " + pathToCertificate);
        System.out.println("keystoretype: " + keystoreType);
        String resourceID = null;
        if (args.length > 2) {
            resourceID = args[2];
        }
        System.out.println("Resource ID: " + resourceID);
        EntitlementVerifierTest verifier = new EntitlementVerifierTest(requestorID,
            tokenToVerify, pathToCertificate, keystoreType, keystorePasswd, resourceID);
        verifier.verifyToken();
    } 

    protected EntitlementVerifierTest(String inRequestorID,
                                      String inTokenToVerify,
                                      String inPathToCertificate,
                                      String inKeystoreType,
                                      String inKeystorePasswd, String inResourceID) {
        mRequestorID = inRequestorID;
        mTokenToVerify = inTokenToVerify;
        mPathToCertificate = inPathToCertificate;
        mKeystoreType = inKeystoreType;
        mKeystorePasswd = inKeystorePasswd;
        mResourceID = inResourceID;
    } 

    protected void verifyToken() {
        // It is expected that the SignatureVerificationCredential and 
        // CryptoDataHolder could be created at Init time in a web application 
        // and be reused for all token verifications. 
        CryptoDataHolder cryptoData = createCryptoDataHolder(mPathToCertificate, mKeystoreType, mKeystorePasswd);
        ITokenVerifierFactory tokenVerifierFactory = new SimpleTokenPKISignatureVerifierFactory();
        ITokenVerifier tokenVerifier = tokenVerifierFactory.getInstance(mRequestorID, mTokenToVerify, cryptoData);
        ITokenVerifier.eReturnValue status = tokenVerifier.isValid(mResourceID);
        System.out.println("Is token Valid? : " + status.toString());
        System.out.println("Token User ID: " + tokenVerifier.getUserSessionGUID());
        System.out.println("Token was generated at: " + tokenVerifier.getTimeIssued());

        System.out.println("Token Mvpd ID: " + tokenVerifier.getMvpdId());
        System.out.println("Token Proxy Mvpd ID: " + tokenVerifier.getProxyMvpdId());
    } 
    
    protected CryptoDataHolder createCryptoDataHolder(String pathToCertificate,
                                                      String keystoreType, String keystorePasswd) {
        SignatureVerificationCredential verificationCredential =
            readShortTokenVerificationCredential(pathToCertificate, keystoreType, keystorePasswd);
        CryptoDataHolder cryptoData = new CryptoDataHolder();
        cryptoData.setCertificateInfo(verificationCredential);
        return cryptoData;
    } 
    
    protected SignatureVerificationCredential readShortTokenVerificationCredential(String keystoreFile,
                                                                                   String keystoreType,
                                                                                   String keystorePasswd) {
        SignatureVerificationCredential cred = null; 
        if (keystoreFile != null){
            try (InputStream certInputStream =
                    EntitlementVerifierTest.class.getClassLoader().getResourceAsStream(keystoreFile)) {
                // load the keystore file 
                if (certInputStream != null) {
                    cred = new SignatureVerificationCredential(certInputStream, keystorePasswd, keystoreType);          
                }
            }
            catch (Exception e) {
                System.out.println("Error creating short token server credentials: " + e.getMessage());
            }
        }
        if (cred == null || !cred.isValid()) {
            throw new IllegalStateException("Error creating short token server credentials");
        } 
        return cred;
    } 
}
```

## API DE REST V2 {#rest-api-v2}

El token de medios se puede recuperar mediante la siguiente API:

* [Recuperar decisiones de autorización utilizando mvpd específico](/help/authentication/integration-guide-programmers/rest-apis/rest-api-v2/apis/decisions-apis/rest-api-v2-decisions-apis-retrieve-authorization-decisions-using-specific-mvpd.md)

Consulte las secciones **Respuesta** y **Ejemplos** de la API anterior para comprender la estructura de las decisiones de autorización y los tokens de medios.

>[!IMPORTANT]
>
> La aplicación cliente no necesita consultar un extremo independiente para recuperar los [tokens multimedia](/help/authentication/integration-guide-programmers/features-standard/entitlements/media-tokens.md), ya que ya están incluidos en las decisiones de autorización que permiten el acceso de los usuarios.

Para obtener más información acerca de cómo y cuándo integrar la API anterior, consulte el siguiente documento:

* [Flujo de autorización básico realizado en la aplicación principal](/help/authentication/integration-guide-programmers/rest-apis/rest-api-v2/flows/basic-access-flows/rest-api-v2-basic-authorization-primary-application-flow.md)

>[!MORELIKETHIS]
>
> [Preguntas frecuentes sobre la fase de autorización](/help/authentication/integration-guide-programmers/rest-apis/rest-api-v2/rest-api-v2-faqs.md#authorization-phase-faqs-general)
