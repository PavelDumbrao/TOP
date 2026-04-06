# claude-haiku-4-5

## Primary
- order=1 | provider=`anideaai.com` | backend=`claude-haiku-4-5-20251001` | api_base=`https://anideaai.com`
- order=2 | provider=`poloai.top` | backend=`claude-haiku-4-5-20251001` | api_base=`https://poloai.top/v1`
- order=3 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`

## Fallback 1
- alias=`gengruihuan-claude-haiku-4-5` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 2
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=true
- diagnostic_only=false

# claude-haiku-4-5-thinking

## Primary
- order=1 | provider=`anideaai.com` | backend=`claude-haiku-4-5-20251001-thinking` | api_base=`https://anideaai.com`
- order=2 | provider=`poloai.top` | backend=`claude-haiku-4-5-20251001-thinking` | api_base=`https://poloai.top`
- order=3 | provider=`jeniya.top` | backend=`claude-haiku-4-5-20251001-thinking` | api_base=`https://jeniya.top`

## Fallback 1
- alias=`claude-haiku-4-5` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`claude-haiku-4-5-20251001` | api_base=`https://anideaai.com`
  - order=2 | provider=`poloai.top` | backend=`claude-haiku-4-5-20251001` | api_base=`https://poloai.top/v1`
  - order=3 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`

## Fallback 2
- alias=`gengruihuan-claude-haiku-4-5` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=false
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# claude-opus-4-5

## Primary
- order=1 | provider=`cubence` | backend=`claude-opus-4-5-20251101` | api_base=`http://claude-cli-wrapper-relay:8080`

## Fallback 1
- none

## Fallback 2
- none

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=true
- diagnostic_only=false

# claude-opus-4-5-thinking

## Primary
- order=1 | provider=`anideaai.com` | backend=`claude-opus-4-5-20251101-thinking` | api_base=`https://anideaai.com`
- order=2 | provider=`jeniya.top` | backend=`claude-opus-4-5-20251101-thinking` | api_base=`https://jeniya.top/v1`

## Fallback 1
- none

## Fallback 2
- none

## Fallback 3
- none

## Notes
- visible_in_runtime=false
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# claude-opus-4-6

## Primary
- order=1 | provider=`anideaai.com` | backend=`claude-opus-4-6` | api_base=`https://anideaai.com`

## Fallback 1
- alias=`gengruihuan-claude-opus-4-6` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-opus-4-6` | api_base=`https://gengruihuan.cn`
- alias=`claude-sonnet-4-6` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`claude-sonnet-4-6` | api_base=`https://anideaai.com`

## Fallback 2
- alias=`gengruihuan-claude-sonnet-4-6` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-sonnet-4-6` | api_base=`https://gengruihuan.cn`
- alias=`claude-haiku-4-5` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`claude-haiku-4-5-20251001` | api_base=`https://anideaai.com`
  - order=2 | provider=`poloai.top` | backend=`claude-haiku-4-5-20251001` | api_base=`https://poloai.top/v1`
  - order=3 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`

## Fallback 3
- alias=`gengruihuan-claude-haiku-4-5` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# claude-opus-4-6-thinking

## Primary
- order=1 | provider=`anideaai.com` | backend=`claude-opus-4-6-thinking` | api_base=`https://anideaai.com`
- order=2 | provider=`jeniya.top` | backend=`claude-opus-4-6-thinking` | api_base=`https://jeniya.top`
- order=3 | provider=`gengruihuan.cn` | backend=`claude-opus-4-6-thinking` | api_base=`https://gengruihuan.cn`

## Fallback 1
- alias=`claude-opus-4-6` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`claude-opus-4-6` | api_base=`https://anideaai.com`

## Fallback 2
- alias=`gengruihuan-claude-opus-4-6` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-opus-4-6` | api_base=`https://gengruihuan.cn`
- alias=`claude-sonnet-4-6` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`claude-sonnet-4-6` | api_base=`https://anideaai.com`

## Fallback 3
- alias=`gengruihuan-claude-sonnet-4-6` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-sonnet-4-6` | api_base=`https://gengruihuan.cn`
- alias=`claude-haiku-4-5` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`claude-haiku-4-5-20251001` | api_base=`https://anideaai.com`
  - order=2 | provider=`poloai.top` | backend=`claude-haiku-4-5-20251001` | api_base=`https://poloai.top/v1`
  - order=3 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`

## Notes
- visible_in_runtime=false
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# claude-sonnet-4-5

## Primary
- order=1 | provider=`cubence` | backend=`claude-sonnet-4-5-20250929` | api_base=`http://claude-cli-wrapper-relay:8080`

## Fallback 1
- none

## Fallback 2
- none

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=true
- diagnostic_only=false

# claude-sonnet-4-5-thinking

## Primary
- order=1 | provider=`anideaai.com` | backend=`claude-sonnet-4-5-20250929-thinking` | api_base=`https://anideaai.com`
- order=2 | provider=`poloai.top` | backend=`claude-sonnet-4-5-20250929-thinking` | api_base=`https://poloai.top/v1`
- order=3 | provider=`jeniya.top` | backend=`claude-sonnet-4-5-20250929-thinking` | api_base=`https://jeniya.top/v1`

## Fallback 1
- none

## Fallback 2
- none

## Fallback 3
- none

## Notes
- visible_in_runtime=false
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# claude-sonnet-4-6

## Primary
- order=1 | provider=`anideaai.com` | backend=`claude-sonnet-4-6` | api_base=`https://anideaai.com`

## Fallback 1
- alias=`gengruihuan-claude-sonnet-4-6` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-sonnet-4-6` | api_base=`https://gengruihuan.cn`
- alias=`claude-haiku-4-5` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`claude-haiku-4-5-20251001` | api_base=`https://anideaai.com`
  - order=2 | provider=`poloai.top` | backend=`claude-haiku-4-5-20251001` | api_base=`https://poloai.top/v1`
  - order=3 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`

## Fallback 2
- alias=`gengruihuan-claude-haiku-4-5` | category=`provider_canary`
  - order=1 | provider=`gengruihuan.cn` | backend=`claude-haiku-4-5-20251001` | api_base=`https://gengruihuan.cn`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-2.5-flash

## Primary
- order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 2
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-2.5-flash-lite

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash-lite` | api_base=`https://poloai.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash-lite` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-2.5-flash-thinking

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash-thinking` | api_base=`https://poloai.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash-thinking` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-3-flash-preview

## Primary
- order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 2
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-3-flash-preview-nothinking

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview-nothinking` | api_base=`https://poloai.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview-nothinking` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-3-flash-preview-thinking

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview-thinking` | api_base=`https://poloai.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview-thinking` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-3.1-pro-preview

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview` | api_base=`https://poloai.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-3.1-pro-preview-high

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview-high` | api_base=`https://poloai.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview-high` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-3.1-pro-preview` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview` | api_base=`https://poloai.top/v1`
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-3.1-pro-preview-low

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview-low` | api_base=`https://poloai.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview-low` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-3.1-pro-preview` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview` | api_base=`https://poloai.top/v1`
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gemini-3.1-pro-preview-medium

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview-medium` | api_base=`https://poloai.top/v1`
- order=2 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview-medium` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gemini-3.1-pro-preview` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3.1-pro-preview` | api_base=`https://poloai.top/v1`
- alias=`gemini-3-flash-preview` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-3-flash-preview` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gemini-2.5-flash` | category=`public`
  - order=1 | provider=`jeniya.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://jeniya.top/v1`
  - order=2 | provider=`poloai.top` | backend=`openai/gemini-2.5-flash` | api_base=`https://poloai.top/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-4o

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gpt-4o` | api_base=`https://poloai.top/v1`
- order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o` | api_base=`https://jeniya.top/v1`
- order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 1
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 2
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-4o-mini

## Primary
- order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
- order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
- order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 1
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.3-codex

## Primary
- order=1 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.3-codex` | api_base=`https://anideaai.com/v1`
- order=2 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.3-codex` | api_base=`https://gengruihuan.cn/v1`
- order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.3-codex` | api_base=`https://jeniya.top/v1`

## Fallback 1
- alias=`gpt-5.4` | category=`public`
  - order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4` | api_base=`https://gengruihuan.cn/v1`
  - order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`
  - order=4 | provider=`poloai.top` | backend=`openai/gpt-5.4` | api_base=`https://poloai.top/v1`
- alias=`gpt-4o` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.3-codex-high

## Primary
- order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.3-codex-high` | api_base=`https://gengruihuan.cn/v1`
- order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.3-codex` | api_base=`https://anideaai.com/v1`
- order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.3-codex` | api_base=`https://jeniya.top/v1`

## Fallback 1
- alias=`gpt-5.3-codex` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.3-codex` | api_base=`https://anideaai.com/v1`
  - order=2 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.3-codex` | api_base=`https://gengruihuan.cn/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.3-codex` | api_base=`https://jeniya.top/v1`
- alias=`gpt-5.4` | category=`public`
  - order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4` | api_base=`https://gengruihuan.cn/v1`
  - order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`
  - order=4 | provider=`poloai.top` | backend=`openai/gpt-5.4` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gpt-4o` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.3-codex-xhigh

## Primary
- order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.3-codex-xhigh` | api_base=`https://gengruihuan.cn/v1`
- order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.3-codex` | api_base=`https://anideaai.com/v1`
- order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.3-codex` | api_base=`https://jeniya.top/v1`

## Fallback 1
- alias=`gpt-5.3-codex-high` | category=`public`
  - order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.3-codex-high` | api_base=`https://gengruihuan.cn/v1`
  - order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.3-codex` | api_base=`https://anideaai.com/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.3-codex` | api_base=`https://jeniya.top/v1`
- alias=`gpt-5.4` | category=`public`
  - order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4` | api_base=`https://gengruihuan.cn/v1`
  - order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`
  - order=4 | provider=`poloai.top` | backend=`openai/gpt-5.4` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gpt-5.3-codex` | category=`public`
  - order=1 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.3-codex` | api_base=`https://anideaai.com/v1`
  - order=2 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.3-codex` | api_base=`https://gengruihuan.cn/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.3-codex` | api_base=`https://jeniya.top/v1`
- alias=`gpt-4o` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.4

## Primary
- order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4` | api_base=`https://gengruihuan.cn/v1`
- order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`
- order=4 | provider=`poloai.top` | backend=`openai/gpt-5.4` | api_base=`https://poloai.top/v1`

## Fallback 1
- alias=`gpt-4o` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 2
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.4-high

## Primary
- order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4-high` | api_base=`https://gengruihuan.cn/v1`
- order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`

## Fallback 1
- alias=`gpt-5.4-medium` | category=`public`
  - order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4-medium` | api_base=`https://gengruihuan.cn/v1`
  - order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`
- alias=`gpt-5.4` | category=`public`
  - order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4` | api_base=`https://gengruihuan.cn/v1`
  - order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`
  - order=4 | provider=`poloai.top` | backend=`openai/gpt-5.4` | api_base=`https://poloai.top/v1`

## Fallback 2
- alias=`gpt-4o` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 3
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.4-medium

## Primary
- order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4-medium` | api_base=`https://gengruihuan.cn/v1`
- order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`

## Fallback 1
- alias=`gpt-5.4` | category=`public`
  - order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4` | api_base=`https://gengruihuan.cn/v1`
  - order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`
  - order=4 | provider=`poloai.top` | backend=`openai/gpt-5.4` | api_base=`https://poloai.top/v1`
- alias=`gpt-4o` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.4-mini

## Primary
- order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4-mini` | api_base=`https://gengruihuan.cn/v1`
- order=2 | provider=`jeniya.top` | backend=`openai/gpt-5.4-mini-2026-03-17` | api_base=`https://jeniya.top/v1`
- order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4-mini-2026-03-17` | api_base=`https://jeniya.top/v1`

## Fallback 1
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 2
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.4-nano

## Primary
- order=1 | provider=`jeniya.top` | backend=`openai/gpt-5.4-nano-2026-03-17` | api_base=`https://jeniya.top/v1`
- order=2 | provider=`jeniya.top` | backend=`openai/gpt-5.4-nano-2026-03-17` | api_base=`https://jeniya.top/v1`
- order=3 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4-mini` | api_base=`https://gengruihuan.cn/v1`

## Fallback 1
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 2
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.4-search

## Primary
- order=1 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4-openai-compact` | api_base=`https://anideaai.com/v1`
- order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4-medium-openai-compact` | api_base=`https://anideaai.com/v1`

## Fallback 1
- none

## Fallback 2
- none

## Fallback 3
- none

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false

# gpt-5.4-thinking

## Primary
- order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4` | api_base=`https://gengruihuan.cn/v1`
- order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`

## Fallback 1
- alias=`gpt-5.4` | category=`public`
  - order=1 | provider=`gengruihuan.cn` | backend=`openai/gpt-5.4` | api_base=`https://gengruihuan.cn/v1`
  - order=2 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
  - order=3 | provider=`jeniya.top` | backend=`openai/gpt-5.4` | api_base=`https://jeniya.top/v1`
  - order=4 | provider=`poloai.top` | backend=`openai/gpt-5.4` | api_base=`https://poloai.top/v1`
- alias=`gpt-4o` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`

## Fallback 2
- alias=`gpt-4o-mini` | category=`public`
  - order=1 | provider=`poloai.top` | backend=`openai/gpt-4o-mini` | api_base=`https://poloai.top/v1`
  - order=2 | provider=`jeniya.top` | backend=`openai/gpt-4o-mini` | api_base=`https://jeniya.top/v1`
  - order=3 | provider=`anideaai.com` | backend=`openai/responses/gpt-5.4` | api_base=`https://anideaai.com/v1`
- alias=`gpt-4.1-mini` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Fallback 3
- alias=`gpt-4.1-nano` | category=`alias_only_fallback_target`
  - no direct deployment rows found

## Notes
- visible_in_runtime=true
- hidden_in_config=false
- raw_version_leak=false
- diagnostic_only=false
