`before { expect { require 'coderay' }.not_to raise_error }`
`expect(highlighter.highlight(['[:ok, "ok"]']).first).not_to be_highlighted`
`table.raw.flatten.each do |string|`
  `expect(all_output).not_to include(string)`
`end`
`expect(main).not_to respond_to(*method_names)`